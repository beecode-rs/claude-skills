# App Boot Layer (ABL)

The App Boot Layer owns application startup and shutdown: it brings resources up in dependency order before the app serves anything, and takes them down gracefully when the app stops.

## Contents

- [Implementation Package](#implementation-package)
- [What Belongs Here](#what-belongs-here)
- [Setup Triggers Are Life Cycles](#setup-triggers-are-life-cycles)
- [File Organization](#file-organization)
- [Life Cycle Shape](#life-cycle-shape)
- [Flow Order](#flow-order)
- [Graceful Shutdown](#graceful-shutdown)
- [Testing Considerations](#testing-considerations)
- [Key Takeaways](#key-takeaways)

## Implementation Package

The layer is built on **[`@beecode/msh-app-boot`](https://github.com/beecode-rs/msh-app-boot)**: `LifeCycle` (one init/destroy unit), `AppFlow` (the ordered list of life cycles), and `AppStarter` (runs the flow and wires `SIGTERM`/`SIGINT` to a graceful stop). **Before writing app-boot code, use the `implementing-msh` skill** to get the exact API for the installed version; the snippets below show the shape, not a pinned API.

## What Belongs Here

Anything that must happen **once, while the app starts or stops**:

- Loading persisted state into memory (`settingsRepoSingleton().init()`)
- Opening connections, running migrations
- Registering controllers (`ipcRouter.register()`, `rxjsBusRouterSingleton().register()`)
- Starting pollers, schedulers, windows, trays
- Tearing all of that down in reverse order

A "use case" or "service" whose only job is to run at startup is misfiled: it is a life cycle. Conversely, a life cycle holds **no business logic** of its own. It calls into the business, controller, or lib layer. Reusable logic found inside a life cycle is extracted to a service (domain-aware) or lib module (infrastructure), and when that logic must keep state across calls it becomes a `-singleton` there.

## Setup Triggers Are Life Cycles

Every setup step of the application is one call that a life cycle makes from its create hook, and the flow lists those life cycles in one place. Nothing else may start setup. That is what prevents cascade execution: when a module triggers the setup of another module, the setup is hidden, because the file name of the first module does not mention it and the import graph decides when it runs.

- **A module's top level only defines things**: its exports, the resolver call in `config.ts`, a `singletonPattern` accessor. It never triggers the setup of another module. `config.ts` resolving the environment is config setting up config. `config.ts` calling `setAppBootLogger(logger())` is config setting up the logger, and that is hidden code
- **Each trigger is its own life cycle**, even when there is nothing to tear down. The destroy hook stays and returns `undefined`, so the step is visible in the flow, in the shutdown log and in a test's smaller flow

❌ Triggers outside a life cycle. In `config.ts` the top level sets up the logger; `logger-setup.ts` exists only for what it does at load time, so `main.ts` imports it for that side effect; the cache singleton opens its connection at import:

```typescript
// src/util/config.ts
setAppBootLogger(logger())

// src/util/logger-setup.ts
setAppBootLogger(logger())

// src/main.ts
import '#src/util/logger-setup'

// src/lib/redis-cache-singleton.ts
void cacheSingleton().connect()
```

✅ The logger is handed over in the entry point, right before the starter; the cache connection is a life cycle:

```typescript
// src/main.ts
import 'reflect-metadata'

import { AppStarter, setAppBootLogger } from '@beecode/msh-app-boot'

import { DesktopApp } from '#src/app-boot/desktop-app'
import { logger } from '#src/util/logger'

setAppBootLogger(logger())

new AppStarter(new DesktopApp()).start().catch((err: unknown) => {
  logger().error('Desktop app failed to start', { error: err })
  process.exit(1)
})
```

```typescript
// src/app-boot/life-cycle/cache-life-cycle.ts
import { LifeCycle } from '@beecode/msh-app-boot'

import { cacheSingleton } from '#src/lib/redis-cache-singleton'

export class CacheLifeCycle extends LifeCycle {
  constructor() {
    super({ name: 'Cache' })
  }

  protected async _createFn(): Promise<void> {
    await cacheSingleton().connect()
  }

  protected async _destroyFn(): Promise<void> {
    await cacheSingleton().quit()
  }
}
```

### What the entry point keeps

Three kinds of line may sit in the entry point ahead of the starter, and nothing else:

- **The boot library's logger:** `setAppBootLogger(logger())` on the line before `new AppStarter(...)`. The starter logs every create and destroy step through that logger, and a life cycle cannot do this job: its create hook only runs inside `AppStarter.start()`, so a logger life cycle loses its own start line and leaves any step listed ahead of it failing silently
- **An error tracker** that must be live before any life cycle runs, because its job is to catch what the boot itself throws (`errorReporterService.init()`)
- **A side-effect shim** a framework needs as its first import (`import 'reflect-metadata'`)

## File Organization

```
src/app-boot/
├── desktop-app.ts                   # the AppFlow: the ordered list of life cycles
└── life-cycle/
    ├── settings-life-cycle.ts       # SettingsLifeCycle - first: loads settings into memory
    ├── ipc-router-life-cycle.ts     # IpcRouterLifeCycle - calls ipcRouter.register()
    ├── app-window-life-cycle.ts     # AppWindowLifeCycle
    ├── usage-poll-life-cycle.ts     # UsagePollLifeCycle
    └── sessions-poll-life-cycle.ts  # SessionsPollLifeCycle
```

- Every life cycle is a class in `app-boot/life-cycle/`, file `<name>-life-cycle.ts`, export `<Name>LifeCycle`
- The flow file is named for **what the app is** (`desktop-app.ts`, `api-server.ts`, `worker.ts`), never after the project (`usage-pulse-app-flow.ts`)
- The process entry point (`src/index.ts`, `src/main/index.ts`) hands the boot library its logger and starts the flow

A complete standalone worked example (AppFlow, database + express life cycles, `AppStarter` entry point) is `references/architecture/example-app.md`.

## Life Cycle Shape

```typescript
// src/app-boot/life-cycle/settings-life-cycle.ts
import { LifeCycle } from '@beecode/msh-app-boot'

import { settingsRepoSingleton } from '#src/business/repo/settings-repo-singleton'
import { schedulingServiceSingleton } from '#src/business/service/scheduling-service-singleton'
import { logger } from '#src/util/logger'

export class SettingsLifeCycle extends LifeCycle {
  constructor() {
    super({ name: 'Settings' })
  }

  protected async _createFn(): Promise<void> {
    await settingsRepoSingleton().init()
    await schedulingServiceSingleton().syncRegistrations().catch((err: unknown) => {
      logger().error('schedule sync failed on boot', err)
    })
  }

  protected async _destroyFn(): Promise<void> {
    return undefined
  }
}
```

```typescript
// src/app-boot/life-cycle/ipc-router-life-cycle.ts
export class IpcRouterLifeCycle extends LifeCycle {
  constructor() {
    super({ name: 'IpcRouter' })
  }

  protected async _createFn(): Promise<void> {
    ipcRouter.register()
  }

  protected async _destroyFn(): Promise<void> {
    ipcRouter.unregister()
  }
}
```

Rules:

- **`_createFn` / `_destroyFn` only.** A life cycle exposes nothing else. No public getters (`getWindow()`) for other modules to reach into: when other code needs something a life cycle created (a window handle, a connection), that thing is owned by a `-singleton` in the lib or business layer, the life cycle sets it up, and consumers read it from the singleton
- **Delegate, don't implement.** Registration code (which channel maps to which handler) lives in the controller layer; the life cycle only calls `register()`. Loading logic lives in the repo; the life cycle only calls `init()`
- **Collaborators come from imports**, not from constructor params
- **Settings (or whatever everything else reads) goes first.** Every later life cycle may call `settingsRepoSingleton().fetch()` synchronously

## Flow Order

```typescript
// src/app-boot/desktop-app.ts
import { AppFlow } from '@beecode/msh-app-boot'

export class DesktopApp extends AppFlow {
  constructor() {
    super(
      new SettingsLifeCycle(),
      new IpcRouterLifeCycle(),
      [new UsagePollLifeCycle(), new SessionsPollLifeCycle()],
      new AppWindowLifeCycle(),
    )
  }
}
```

- A single life cycle entry runs alone; an array entry runs its members in parallel
- The list runs top to bottom on start and in reverse on stop, so what started last stops first
- Order by dependency: **foundation** (state, connections, migrations, event bus) sequentially, then **interfaces** (routers, pollers, windows, HTTP, queues, cron) in parallel where they are independent

## Graceful Shutdown

Never kill the app mid-work. On stop:

1. **Deactivate listeners**: stop accepting HTTP requests, stop consuming queues, stop cron triggers, unregister routers
2. **Wait for in-flight work** to finish
3. **Release resources**: close connections, flush logs

`AppStarter` wires `SIGTERM`/`SIGINT` to this sequence. Shutdown errors are always logged, because a failure there is otherwise invisible until data is lost.

## Testing Considerations

Tests boot only the life cycles they need by building a smaller flow (for example settings + IPC router, without windows or pollers). Because life cycles have no public API beyond create/destroy, the behavior under test is observed through the singletons and routers they set up. For test patterns, use the `contract-testing-ts` skill.

## Key Takeaways

1. **Use `@beecode/msh-app-boot`**, and check the installed version with the `implementing-msh` skill
2. **One life cycle per concern**, in `app-boot/life-cycle/`, class `<Name>LifeCycle`
3. **Life cycles delegate**: they call `init()` / `register()` / `start()` on other layers and hold no business logic
4. **No public getters on life cycles**: shared state lives in a lib/business `-singleton`
5. **Startup work belongs here**, not in use cases
6. **Order by dependency**: foundation sequentially, interfaces in parallel; shutdown runs in reverse
7. **Every setup trigger is a life cycle**, with one exception: the boot library's logger is handed over in the entry point, on the line before the starter, next to an error tracker that must catch boot failures and a framework's first-import shim

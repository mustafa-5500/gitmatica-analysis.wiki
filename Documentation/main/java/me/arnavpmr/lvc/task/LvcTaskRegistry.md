# LvcTaskRegistry

> **Software Detailed Documentation:** [LvcTaskRegistry_SDD.md](./LvcTaskRegistry_SDD.md)  
> **Source File:** [LvcTaskRegistry.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/task/LvcTaskRegistry.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [LvcTaskRegistry (Constructor)](#lvctaskregistry-constructor)
- [tryAcquire](#tryacquire)
- [tryAcquireBackground](#tryacquirebackground)
- [release](#release)
- [isActive](#isactive)
- [setAbortCleanup](#setabortcleanup)
- [abortActiveOperationForWorldUnload](#abortactiveoperationforworldunload)
- [currentWorldEpoch](#currentworldepoch)
- [isCurrentWorldEpoch](#iscurrentworldepoch)
- [isLvcTask](#islvctask)
- [hasActiveOperation](#hasactiveoperation)
- [activeOperationName](#activeoperationname)
- [displayOperationName](#displayoperationname)
- [activeOperation](#activeoperation)
- [hasActiveBackgroundOperation](#hasactivebackgroundoperation)
- [BackgroundOperationKey (record)](#backgroundoperationkey-record)
- [of](#of)
- [See Also](#see-also)


## Usage

`LvcTaskRegistry` is the process-wide, all-static admission registry for LVC operations. GUI workflows and controllers call `tryAcquire` before scheduling a foreground task and `tryAcquireBackground` before loading a background overlay or change view; both calls are atomic check-and-create operations, and `LvcTaskBase` automatically calls `release` when a task stops. The registry holds at most one foreground operation and, in practice, at most one background operation at a time, and it also owns the world epoch used by `LvcTaskEpoch` to suppress callbacks from tasks that outlived a world unload. `GitmaticaWorldLoadListener` calls `abortActiveOperationForWorldUnload` before a world change; the abort path clears the registry, runs the optional cleanup and removes every LVC task from both Litematica schedulers.

---

## Decomposition Diagram

Function-level call decomposition for `LvcTaskRegistry.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

```plantuml
@startuml

'
' Light theme
'

'
' Colors
'
!$color_bg = "#FFFFFF"
!$color_fg = "#000000"
!$color_arrow = "#6b7280"

!$color_primary = "#333333"
!$color_sydd_bg = "#f0f7ff"
!$color_sydd_border = "#a9baccff"
!$color_sydd_main_border = "#2b6cb0"

!$color_srs_bg = "#fffbea"
!$color_srs_border = "#b7791f"

!$color_component_bg = "#e2e8f0"
!$color_component_border = "#4a5568"
!$color_external_component_bg = "#8eb2c0"
!$color_external_component_border = "#355360"

skinparam {
  BackgroundColor $color_bg

  DefaultFontName "Segoe UI"
  DefaultFontColor $color_fg

  ArrowColor $color_arrow
  ArrowFontSize 10
  ArrowFontStyle bold

  RectangleBackgroundColor $color_bg
  RectangleBorderColor $color_primary
  RectangleBorderThickness 2

  ComponentBackgroundColor $color_sydd_bg
  ComponentBorderColor $color_sydd_main_border
  ComponentBorderThickness 2

  ComponentStereotypeFontColor $color_fg
  Shadowing false
}

skinparam rectangle<<ZC>> {
  BackgroundColor $color_bg
  BorderColor $color_primary
  BorderThickness 2
}

skinparam rectangle<<SyDD>> {
  BackgroundColor $color_sydd_bg
  BorderColor $color_sydd_border
  BorderThickness 2
  BorderStyle dashed
}

skinparam rectangle<<SyDDMain>> {
  FontStyle plain
  BackgroundColor $color_sydd_bg
  BorderColor $color_sydd_main_border
  BorderThickness 2
  BorderStyle solid
}

skinparam rectangle<<SRS>> {
  BackgroundColor $color_srs_bg
  BorderColor $color_srs_border
  BorderThickness 2
  BorderStyle solid
}

skinparam rectangle<<SRSMain>> {
  FontStyle plain
  BackgroundColor $color_srs_bg
  BorderColor $color_srs_border
  BorderThickness 2
  BorderStyle solid
}

skinparam component<<External>> {
  BackgroundColor $color_external_component_bg
  BorderColor $color_external_component_border
  BorderThickness 2
  BorderStyle dashed
}


skinparam rectangle<<FileLevel>> {
  BackgroundColor #dbeafe
  BorderColor #2b6cb0
  BorderThickness 2
}
skinparam rectangle<<ClassLevel>> {
  BackgroundColor #eff6ff
  BorderColor #5b7fb6
  BorderThickness 1
}
skinparam component<<FunctionLevel>> {
  BackgroundColor #f8fbff
  BorderColor #6b8bbd
  BorderThickness 1
}

hide stereotype
left to right direction
title Function Call Decomposition: main/java/me/arnavpmr/lvc/task/LvcTaskRegistry.java
skinparam packageStyle rectangle

rectangle "LvcTaskRegistry.java" <<FileLevel>> as file_LvcTaskRegistry {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcTaskRegistry {
    component "LvcTaskRegistry.java::<b>BackgroundOperationKey()</b>" <<FunctionLevel>> as m_1
    component "LvcTaskRegistry.java::<b>LvcTaskRegistry()</b>" <<FunctionLevel>> as m_2
    component "LvcTaskRegistry.java::<b>abortActiveOperationForWorldUnload()</b>" <<FunctionLevel>> as m_3
    component "LvcTaskRegistry.java::<b>activeOperation()</b>" <<FunctionLevel>> as m_4
    component "LvcTaskRegistry.java::<b>activeOperationName()</b>" <<FunctionLevel>> as m_5
    component "LvcTaskRegistry.java::<b>currentWorldEpoch()</b>" <<FunctionLevel>> as m_6
    component "LvcTaskRegistry.java::<b>displayOperationName()</b>" <<FunctionLevel>> as m_7
    component "LvcTaskRegistry.java::<b>hasActiveBackgroundOperation()</b>" <<FunctionLevel>> as m_8
    component "LvcTaskRegistry.java::<b>hasActiveOperation()</b>" <<FunctionLevel>> as m_9
    component "LvcTaskRegistry.java::<b>isActive()</b>" <<FunctionLevel>> as m_10
    component "LvcTaskRegistry.java::<b>isCurrentWorldEpoch()</b>" <<FunctionLevel>> as m_11
    component "LvcTaskRegistry.java::<b>isLvcTask()</b>" <<FunctionLevel>> as m_12
    component "LvcTaskRegistry.java::<b>of()</b>" <<FunctionLevel>> as m_13
    component "LvcTaskRegistry.java::<b>release()</b>" <<FunctionLevel>> as m_14
    component "LvcTaskRegistry.java::<b>setAbortCleanup()</b>" <<FunctionLevel>> as m_15
    component "LvcTaskRegistry.java::<b>tryAcquire()</b>" <<FunctionLevel>> as m_16
    component "LvcTaskRegistry.java::<b>tryAcquireBackground()</b>" <<FunctionLevel>> as m_17
  }
}

cloud "LvcOperationHandle()" as ext_11
cloud "clear()" as ext_2
cloud "debug()" as ext_4
cloud "empty()" as ext_10
cloud "id()" as ext_7
cloud "info()" as ext_3
cloud "normalize()" as ext_1
cloud "operationAcquired()" as ext_12
cloud "operationReleased()" as ext_8
cloud "operationTag()" as ext_9
cloud "put()" as ext_14
cloud "removeTasksIf()" as ext_6
cloud "repositoryDirectory()" as ext_13
cloud "run()" as ext_5

m_1 <--> m_13
m_1 <--> m_1
m_1 --> ext_1
m_3 --> ext_2
m_3 --> ext_3
m_3 --> ext_4
m_3 --> ext_5
m_3 --> ext_6
m_5 <--> m_7
m_8 <--> m_13
m_10 --> ext_7
m_13 <--> m_1
m_13 --> ext_1
m_14 --> ext_7
m_14 --> ext_8
m_14 --> ext_4
m_14 --> ext_9
m_15 --> ext_7
m_16 --> ext_10
m_16 --> ext_11
m_16 --> ext_1
m_16 --> ext_12
m_16 <--> m_13
m_17 <--> m_13
m_17 --> ext_10
m_17 --> ext_11
m_17 --> ext_13
m_17 --> ext_14
m_17 --> ext_4
m_17 --> ext_9
@enduml
```

PlantUML sources: [light theme](LvcTaskRegistry_decomposition_light.puml) · [dark theme](LvcTaskRegistry_decomposition_dark.puml)

---

## Fields

- `activeOperation` (`LvcOperationHandle`)  -  Static foreground lease, or null when none is held; read and written only under the `LvcTaskRegistry.class` monitor.
- `activeAbortCleanup` (`Runnable`)  -  Optional cleanup registered by `setAbortCleanup` for the current foreground operation; cleared by `release` and by the world-unload abort.
- `activeBackgroundOperations` (`Map<BackgroundOperationKey, LvcOperationHandle>`)  -  Static `HashMap` of background leases, keyed by operation name plus normalized repository path; a single background operation is admitted at a time because the admission check requires the map to be empty.
- `worldEpoch` (`long`)  -  Static counter incremented once per world unload; handed out by `currentWorldEpoch` and compared by `isCurrentWorldEpoch`.
- `worldUnloadInProgress` (`boolean`)  -  Static guard set while `abortActiveOperationForWorldUnload` is tearing down state; it blocks new acquisitions until the abort completes.

---

## LvcTaskRegistry (Constructor)

### Signature
```java
private LvcTaskRegistry()
```

### Description
Private no-op constructor that prevents instantiation of this static registry. All state lives in static fields and all behavior is reached through static methods, so the class is never constructed.

### Parameters
None.

### Returns
`LvcTaskRegistry` instance.

---

## tryAcquire

### Signature
```java
public static synchronized Optional<LvcOperationHandle> tryAcquire(String name, Path repositoryDirectory)
```

### Description
Attempts to acquire the single foreground operation lease. It null-checks both arguments, then returns `Optional.empty()` when a world unload is in progress, a foreground operation already exists, or any background operation is registered. On success it creates a handle with a fresh `UUID.randomUUID()`, the supplied name and `repositoryDirectory.toAbsolutePath().normalize()`, clears any stale abort cleanup, logs the acquisition through `LvcDiagnostics.operationAcquired` and returns the handle. The method is `synchronized` on the class, so the check and the assignment are atomic with respect to all other registry methods.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `name` | `String` | Human-readable operation name shown in GUI messages; non-null, conventionally prefixed with `"LVC "`. |
| `repositoryDirectory` | `Path` | Repository the operation targets; non-null; stored as an absolute normalized path for diagnostics and handle identity. |

### Returns
`Optional<LvcOperationHandle>`  -  the new foreground handle, or empty when another operation or an unload blocks acquisition.

---

## tryAcquireBackground

### Signature
```java
public static synchronized Optional<LvcOperationHandle> tryAcquireBackground(String name, Path repositoryDirectory)
```

### Description
Same admission policy as `tryAcquire`: it null-checks the arguments, builds a `BackgroundOperationKey` (which normalizes the repository path), and refuses when a world unload, a foreground operation or any existing background operation is present. On success it creates a handle from the normalized key path, stores it under the key, logs the acquisition at debug level and returns it. The global “map must be empty” condition is stricter than the key itself, so a second background operation is rejected even for a different repository.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `name` | `String` | Operation name; non-null and used as part of the background key. |
| `repositoryDirectory` | `Path` | Repository targeted; non-null and normalized by `BackgroundOperationKey.of`. |

### Returns
`Optional<LvcOperationHandle>`  -  the new background handle, or empty when any operation or unload blocks acquisition.

---

## release

### Signature
```java
public static void release(LvcOperationHandle handle)
```

### Description
Releases a previously acquired handle by id. It null-checks the handle, and if it matches the foreground operation it logs the release, clears `activeOperation` and `activeAbortCleanup`, and returns. Otherwise it removes any background entry whose handle has the same UUID and logs the release at debug level. Unknown or already-released handles are silently ignored, which makes release idempotent from the caller's perspective.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `handle` | `LvcOperationHandle` | Handle to release; non-null. Only its `id()` participates in the comparison. |

### Returns
`void`

---

## isActive

### Signature
```java
public static synchronized boolean isActive(LvcOperationHandle handle)
```

### Description
Reports whether the handle is the current foreground operation, comparing UUIDs. Background handles always return `false` here even while registered; background presence is queried with `hasActiveBackgroundOperation`. It null-checks the handle first, so a null argument throws `NullPointerException` rather than returning false.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `handle` | `LvcOperationHandle` | Handle to test; non-null. |

### Returns
`true` only when the handle's id equals the active foreground operation's id.

---

## setAbortCleanup

### Signature
```java
public static synchronized void setAbortCleanup(LvcOperationHandle handle, Runnable cleanup)
```

### Description
Registers a cleanup action that `abortActiveOperationForWorldUnload` runs after clearing the registry. The cleanup is stored only if the handle still identifies the foreground operation; for a stale or background handle the call is a no-op. Registering again replaces the previous action. The cleanup is cleared by `release` and by the abort itself, so it runs at most once per registration.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `handle` | `LvcOperationHandle` | Foreground handle the cleanup belongs to; non-null. |
| `cleanup` | `Runnable` | Action to run during a world-unload abort; non-null, executed outside the registry lock. |

### Returns
`void`

---

## abortActiveOperationForWorldUnload

### Signature
```java
public static void abortActiveOperationForWorldUnload()
```

### Description
Tears down all LVC operation state before the client world changes. Inside one synchronized block it sets `worldUnloadInProgress`, increments `worldEpoch`, captures and clears the foreground handle and its cleanup, and clears the background map while recording its size. Outside the lock it logs either the aborted foreground operation or the number of dropped background operations, runs the foreground cleanup with exceptions caught and logged at debug level, and asks `GitmaticaTaskSchedulers.removeTasksIf` to remove every task accepted by `isLvcTask` from the client scheduler and then, in a `finally`, from the server scheduler. The final `finally` clears `worldUnloadInProgress` even if task removal throws, but such an exception still propagates to the caller. Background operations are dropped without a per-operation cleanup action, and their callbacks are suppressed by the new world epoch if the scheduler later stops them.

### Parameters
None.

### Returns
`void`

---

## currentWorldEpoch

### Signature
```java
static synchronized long currentWorldEpoch()
```

### Description
Returns the current world epoch under the class monitor. `LvcTaskEpoch.capture()` stores this value when a task is constructed, and later compares it through `isCurrentWorldEpoch`. The epoch only increases, so equality means “no world unload happened since the task was created”.

### Parameters
None.

### Returns
`long`  -  the current epoch counter.

---

## isCurrentWorldEpoch

### Signature
```java
static synchronized boolean isCurrentWorldEpoch(long epoch)
```

### Description
Compares a captured epoch with the current counter under the class monitor. It returns true only when they are equal; because `abortActiveOperationForWorldUnload` increments the counter, any captured value from before an unload becomes stale and its callbacks are suppressed.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `epoch` | `long` | Epoch captured earlier by `LvcTaskEpoch.capture()`. |

### Returns
`true` when `epoch == worldEpoch`; `false` for a stale or future value.

---

## isLvcTask

### Signature
```java
private static boolean isLvcTask(Object task)
```

### Description
Predicate used by the world-unload abort: it returns `task instanceof LvcWorldTask`. Every task derived from `LvcTaskBase` implements that marker interface, so all LVC scheduler tasks are matched regardless of their concrete operation. The `Object` parameter lets the method be used directly as a `Predicate<ITask>` method reference in `GitmaticaTaskSchedulers.removeTasksIf`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `task` | `Object` | Candidate task from a Litematica scheduler; may be null or a foreign task. |

### Returns
`true` when the task implements `LvcWorldTask`; `false` otherwise.

---

## hasActiveOperation

### Signature
```java
public static synchronized boolean hasActiveOperation()
```

### Description
Returns true when a world unload is in progress, a foreground operation is held, or at least one background operation is registered. It is the check GUI actions use before starting work that must not overlap any LVC operation; it does not distinguish the operation kind, and it does not verify that a recorded handle is still alive.

### Parameters
None.

### Returns
`true` when any foreground or background operation is tracked or an unload is running.

---

## activeOperationName

### Signature
```java
public static synchronized String activeOperationName()
```

### Description
Returns a display name for the operation currently blocking acquisition. A foreground operation wins and its name is passed through `displayOperationName`, which strips the `"LVC "` prefix. During a world unload it returns the literal `"World unload"`. Otherwise it returns the first background handle's display name; because the map is a `HashMap`, that choice is unspecified if several entries ever coexist, and it returns the empty string when nothing is active. The method does not null-check any handle name, but handles are always created with non-null names.

### Parameters
None.

### Returns
`String`  -  display name without the `"LVC "` prefix, `"World unload"`, or `""` when idle.

---

## displayOperationName

### Signature
```java
private static String displayOperationName(String name)
```

### Description
Returns `name.substring(4)` when the name starts with the exact prefix `"LVC "`, otherwise returns the name unchanged. It is used only for user-facing messages; the stored handle names keep the prefix. A null name would throw `NullPointerException`, but all handles are created with non-null names.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `name` | `String` | Operation name to shorten; non-null in every call path. |

### Returns
`String`  -  the name without a leading `"LVC "`, or the original name.

---

## activeOperation

### Signature
```java
public static synchronized Optional<LvcOperationHandle> activeOperation()
```

### Description
Returns the current foreground handle, if any, as an `Optional`. It exposes only the foreground lease; background handles are not returned even when registered. The handle's fields are immutable, so sharing the reference outside the lock is safe.

### Parameters
None.

### Returns
`Optional<LvcOperationHandle>`  -  the active foreground handle, or empty.

---

## hasActiveBackgroundOperation

### Signature
```java
public static synchronized boolean hasActiveBackgroundOperation(String name, Path repositoryDirectory)
```

### Description
Returns whether a background operation is registered for the exact `(name, normalized repository)` key. It builds the key with `BackgroundOperationKey.of`, which calls `repositoryDirectory.toAbsolutePath().normalize()`, so an equivalent relative path and absolute path match. Unlike the acquisition methods it performs no null checks of its own; a null directory fails inside `of`, and a null name is allowed by record equality.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `name` | `String` | Operation name; matched exactly against the stored key. |
| `repositoryDirectory` | `Path` | Repository path; normalized before lookup. |

### Returns
`true` when the normalized key is present in the background map.

---

## BackgroundOperationKey (record)

### Signature
```java
private record BackgroundOperationKey(String name, Path repositoryDirectory)
```

### Description
Private nested record used as the background-map key. Its components are the operation name and the absolute normalized repository path supplied by `of`; the implicit canonical constructor performs no validation and no defensive copy, so the record relies on `of` to establish path normalization. Record equality compares both components, which is what lets an equivalent path look up an existing operation. The record is never exposed outside the registry.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `name` | `String` | Operation name; passed through unchanged. |
| `repositoryDirectory` | `Path` | Already normalized by `of` for map lookups. |

### Returns
`BackgroundOperationKey` instance.

---

## of

### Signature
```java
private static BackgroundOperationKey of(String name, Path repositoryDirectory)
```

### Description
Builds a lookup key by normalizing the repository path with `toAbsolutePath().normalize()` and pairing it with the name. It is the only construction path used by the registry; both `tryAcquireBackground` and `hasActiveBackgroundOperation` call it, so map keys are compared in normalized form. The method does not null-check either argument; a null path throws `NullPointerException` from `toAbsolutePath`, while a null name is accepted by the record.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `name` | `String` | Operation name; used verbatim. |
| `repositoryDirectory` | `Path` | Repository path to normalize; must be non-null. |

### Returns
`BackgroundOperationKey`  -  the normalized key for map storage or lookup.

---

## See Also

- **Software Detailed Design:** [LvcTaskRegistry_SDD.md](./LvcTaskRegistry_SDD.md)

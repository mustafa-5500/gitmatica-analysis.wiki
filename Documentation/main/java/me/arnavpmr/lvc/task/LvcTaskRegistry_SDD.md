# LvcTaskRegistry — Software Detailed Design

> **API Documentation:** [LvcTaskRegistry.md](./LvcTaskRegistry.md)  
> **Source File:** [LvcTaskRegistry.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/task/LvcTaskRegistry.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `tryAcquire()`](#6-tryacquire)
- [7. `tryAcquireBackground()`](#7-tryacquirebackground)
- [8. `release()`](#8-release)
- [9. `isActive()`](#9-isactive)
- [10. `setAbortCleanup()`](#10-setabortcleanup)
- [11. `abortActiveOperationForWorldUnload()`](#11-abortactiveoperationforworldunload)
- [12. `currentWorldEpoch()`](#12-currentworldepoch)
- [13. `isCurrentWorldEpoch()`](#13-iscurrentworldepoch)
- [14. `isLvcTask()`](#14-islvctask)
- [15. `hasActiveOperation()`](#15-hasactiveoperation)
- [16. `activeOperationName()`](#16-activeoperationname)
- [17. `displayOperationName()`](#17-displayoperationname)
- [18. `activeOperation()`](#18-activeoperation)
- [19. `hasActiveBackgroundOperation()`](#19-hasactivebackgroundoperation)
- [20. `BackgroundOperationKey` (record)](#20-backgroundoperationkey-record)
- [21. `of()`](#21-of)


## Usage

`LvcTaskRegistry` has no instance and no constructor callers: every access is static from the client thread. Workflows in `me.arnavpmr.lvc.gui` first call `tryAcquire` (foreground) or `tryAcquireBackground` (overlay/change-viewer loads) and only create a task when a handle is returned; the GUI then reports `gitmatica.error.lvc_project.operation_running` with `activeOperationName()` otherwise. `LvcTaskBase` releases the handle from its client-thread completion callback, except when a task is aborted by a world unload, in which case the registry has already discarded the state. `GitmaticaWorldLoadListener.onWorldLoadPre` calls `abortActiveOperationForWorldUnload` before a world change, and `LvcTaskEpoch` reads `currentWorldEpoch()` at task construction to decide later whether callbacks still belong to the current world. All state transitions are serialized on the `LvcTaskRegistry.class` monitor.

---

## 1. Overview

The class is the single authority over which LVC operation may touch a repository or the world at a time. It exists because the GUI workflows, the Litematica task scheduler and the overlay loader are independent call sites that would otherwise start overlapping JGit/world work. Admission is deliberately coarse: one foreground operation and one background operation, with “empty background map” required for any new acquisition, so foreground and background work are mutually exclusive. The stored `LvcOperationHandle` carries the UUID, the display name and the normalized repository path that diagnostics print.

World changes need stronger semantics than release. `abortActiveOperationForWorldUnload` first switches `worldUnloadInProgress` on and increments `worldEpoch` inside the monitor, then performs the slow work — cleanup and scheduler task removal — outside it, so no new acquisition can slip in while the state is inconsistent, and newly constructed `LvcTaskEpoch` values cannot match a task that started before the unload. The epoch also explains why the abort does not wait for tasks: every stale task compares its captured epoch, sees a mismatch and suppresses its callback. The foreground abort cleanup is invoked once and its exception is contained, while background handles are discarded without a cleanup hook; their tasks are removed from the schedulers and any later callback they attempt is suppressed by the new epoch.

Nested types: `BackgroundOperationKey`  -  private record `(String name, Path repositoryDirectory)` used as the map key; it has no validation or copies of its own, and its normal factory is `of`, which stores `repositoryDirectory.toAbsolutePath().normalize()` so equivalent paths are equal.

---

## Decomposition Diagram

Function-level call decomposition for `LvcTaskRegistry.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.task;
```

```java
import java.nio.file.Path;
import java.util.HashMap;
import java.util.Map;
import java.util.Objects;
import java.util.Optional;
import java.util.UUID;
import me.arnavpmr.lvc.LvcDiagnostics;
import fi.dy.masa.litematica.scheduler.TaskScheduler;
import me.arnavpmr.lvc.integration.litematica.task.GitmaticaTaskSchedulers;
```

- Java (`Path`, `HashMap`, `Map`, `Objects`, `Optional`, `UUID`)  -  repository keys, the background map, null guards, optional foreground result and handle ids.
- Diagnostics (`LvcDiagnostics`)  -  operation-acquired/released events and abort logging, tagged with the handle where one exists.
- Litematica scheduler (`TaskScheduler`)  -  the two scheduler singletons from which aborted LVC tasks are removed.
- Integration adapter (`GitmaticaTaskSchedulers`)  -  mixin-backed or fallback `removeTasksIf` used to purge tasks without depending on the scheduler implementation.
- Same package (no imports)  -  `LvcOperationHandle`, `LvcWorldTask` and `LvcTaskEpoch`.

---

## 3. Class Declaration

```java
public final class LvcTaskRegistry
{
```

`public final` with only static members and a private constructor: a non-instantiable process-wide registry. There is no inheritance or interface; the class owns its own monitor and exposes synchronized static entry points so callers cannot observe a half-updated admission state.

---

## 4. Instance Fields

```java
private static LvcOperationHandle activeOperation;
private static Runnable activeAbortCleanup;
private static final Map<BackgroundOperationKey, LvcOperationHandle> activeBackgroundOperations;
private static long worldEpoch;
private static boolean worldUnloadInProgress;
```

| Field | Type | Description |
|-------|------|-------------|
| `activeOperation` | `LvcOperationHandle` | Foreground lease; null when idle, assigned only under the class monitor and cleared by `release` or the abort. |
| `activeAbortCleanup` | `Runnable` | Optional cleanup for the foreground lease; written by `setAbortCleanup`, read and cleared by the abort, cleared by `release`. |
| `activeBackgroundOperations` | `Map<BackgroundOperationKey, LvcOperationHandle>` | Final `HashMap` created once; admission requires it to be empty, so it normally holds zero or one entry. |
| `worldEpoch` | `long` | Incremented once per `abortActiveOperationForWorldUnload`; never reset, so old captures always mismatch. |
| `worldUnloadInProgress` | `boolean` | Set true at the start of the abort and false in its outer `finally`; blocks `tryAcquire`/`tryAcquireBackground` and makes `hasActiveOperation` true. |

---

## 5. Constructor

```java
private LvcTaskRegistry()
```

Empty private constructor that makes the static registry non-instantiable. It performs no initialization; the static field initializers (`new HashMap<>()`, zero epoch and false flag) are the complete initial state.

---

## 6. `tryAcquire()`

```java
public static synchronized Optional<LvcOperationHandle> tryAcquire(String name, Path repositoryDirectory)
```

Null-checks `name` and `repositoryDirectory`, then evaluates the three refusal conditions in one expression: `worldUnloadInProgress`, `activeOperation != null`, and `activeBackgroundOperations.isEmpty() == false`. Any of them returns `Optional.empty()` without side effects. Otherwise it creates a new `LvcOperationHandle` with `UUID.randomUUID()`, the supplied name and `repositoryDirectory.toAbsolutePath().normalize()`, assigns it to `activeOperation`, resets `activeAbortCleanup` so a cleanup from an earlier operation cannot fire, logs the acquisition and returns the handle. The method being `synchronized` is what makes the check-and-set atomic against `release` and the abort.

---

## 7. `tryAcquireBackground()`

```java
public static synchronized Optional<LvcOperationHandle> tryAcquireBackground(String name, Path repositoryDirectory)
```

Null-checks the arguments, converts the repository to a `BackgroundOperationKey` through `of`, and applies the same three refusal conditions as the foreground path. On success it builds the handle from `key.repositoryDirectory()` (the normalized path), inserts it into `activeBackgroundOperations`, logs at debug level with the operation tag, and returns it. The resulting exclusivity is global rather than per repository: because admission requires the whole map to be empty, a second background operation is refused even for another directory. The method does not consult `activeAbortCleanup`, which belongs to the foreground operation only.

---

## 8. `release()`

```java
public static void release(LvcOperationHandle handle)
```

Null-checks the handle, then tries the foreground branch first: if `activeOperation` is non-null and has the same `id()`, it logs the release through `LvcDiagnostics.operationReleased`, clears `activeOperation` and `activeAbortCleanup`, and returns. Otherwise it calls `activeBackgroundOperations.values().removeIf(operation -> operation.id().equals(handle.id()))`; a `true` result means a background entry was removed and is logged at debug level. A handle that matches nothing (double release, stale handle, or a background handle passed to a foreground check) is ignored without throwing, which is what makes repeated release calls harmless. The UUID, not object identity or name, is the matching key.

---

## 9. `isActive()`

```java
public static synchronized boolean isActive(LvcOperationHandle handle)
```

Null-checks the handle and returns whether the foreground operation exists and has an equal `id()`. The background map is not consulted: a registered background handle returns false. The method is a point-in-time query under the monitor, so a handle can become inactive immediately after it returns; callers that need a stable lease must rely on task serialization instead of this check.

---

## 10. `setAbortCleanup()`

```java
public static synchronized void setAbortCleanup(LvcOperationHandle handle, Runnable cleanup)
```

Null-checks both arguments, then stores `cleanup` in `activeAbortCleanup` only when `activeOperation` exists and has a matching UUID. For a stale foreground handle or any background handle the call is silently ignored, because there is nowhere to attach the action. Registering a second cleanup overwrites the first without running it. The cleanup is invoked by `abortActiveOperationForWorldUnload` outside the monitor, and both `release` and the abort clear the field so it cannot run twice.

---

## 11. `abortActiveOperationForWorldUnload()`

```java
public static void abortActiveOperationForWorldUnload()
```

The method has four stages. First, a synchronized block sets `worldUnloadInProgress = true`, increments `worldEpoch` into `nextWorldEpoch`, copies `activeOperation` and `activeAbortCleanup` into locals, clears both fields and the background map, and records the number of dropped background entries. Second, outside the lock, it logs the aborted operation at info level when a foreground handle existed, otherwise logs the background count at debug level. Third, it runs the foreground cleanup if both handle and cleanup are non-null, catching any `Exception` and logging `"active operation abort cleanup failed: {}"` with its message so a broken cleanup cannot block the unload. Fourth, it removes tasks from the client `TaskScheduler.getInstanceClient()` and then, in a nested `finally`, from `TaskScheduler.getInstanceServer()`, using `GitmaticaTaskSchedulers.removeTasksIf(..., LvcTaskRegistry::isLvcTask)`; the nesting guarantees the server scheduler is cleaned even if the client call throws. The outer `finally` resets `worldUnloadInProgress` to false regardless of the outcome. The method is not `synchronized` as a whole because the slow phases must not hold the monitor; only the state swap and the flag reset take the lock.

---

## 12. `currentWorldEpoch()`

```java
static synchronized long currentWorldEpoch()
```

Returns `worldEpoch` under the monitor. `LvcTaskEpoch.capture()` calls it when a task is constructed, so the value identifies the world generation in which that task was created. Because the counter only changes in the abort, an unchanged value is a reliable “same world” signal even though the call is just a read.

---

## 13. `isCurrentWorldEpoch()`

```java
static synchronized boolean isCurrentWorldEpoch(long epoch)
```

Compares the supplied value with `worldEpoch` under the monitor and returns true only on equality. `LvcTaskEpoch.isCurrent()` uses it for every callback delivery and completion-listener guard, so a task captured before a world unload reports false afterwards and `LvcTaskBase.deliverCallback` suppresses the GUI callback instead of touching a dead world.

---

## 14. `isLvcTask()`

```java
private static boolean isLvcTask(Object task)
```

Returns `task instanceof LvcWorldTask`. `LvcTaskBase` implements that marker interface, so every scheduler task created through the LVC task base — scan, export, overlay, checkout, apply and their internal phases — matches, while Litematica's own tasks do not. The `Object` parameter matches `Predicate<ITask>` through a method reference at the two `removeTasksIf` call sites. A null task is simply not an instance and returns false.

---

## 15. `hasActiveOperation()`

```java
public static synchronized boolean hasActiveOperation()
```

Returns `worldUnloadInProgress || activeOperation != null || activeBackgroundOperations.isEmpty() == false`. It is the GUI's coarse “something is running” test before starting another action, and it intentionally treats the unload window as busy. It says nothing about which repository an operation targets; workflows that care compare their own repository or query `hasActiveBackgroundOperation`.

---

## 16. `activeOperationName()`

```java
public static synchronized String activeOperationName()
```

Resolves a display name in priority order: the foreground handle's name through `displayOperationName`; the literal `"World unload"` while an unload is in progress; the first background handle's name through `displayOperationName`; then the empty string. The background branch uses a stream over `HashMap.values()`, so with more than one entry the choice would be unspecified, but admission normally keeps the map at zero or one entry. The method never returns null.

---

## 17. `displayOperationName()`

```java
private static String displayOperationName(String name)
```

Returns `name` with the first four characters removed when it starts with `"LVC "`, otherwise returns it unchanged. The check uses `String.startsWith`, not a case-insensitive or trimmed comparison, so `"lvc Export"` or `"  LVC Export"` pass through untouched. It is used only for messages; stored names retain the prefix. A null input would throw `NullPointerException`, but registered handles always carry non-null names.

---

## 18. `activeOperation()`

```java
public static synchronized Optional<LvcOperationHandle> activeOperation()
```

Wraps the foreground field with `Optional.ofNullable`. Only the foreground operation is exposed; callers interested in background loads use `hasActiveBackgroundOperation` because no accessor returns the background handle itself. The returned handle is an immutable record, so the caller may retain it after the monitor is released, though it may already have been released as an operation.

---

## 19. `hasActiveBackgroundOperation()`

```java
public static synchronized boolean hasActiveBackgroundOperation(String name, Path repositoryDirectory)
```

Builds a key with `BackgroundOperationKey.of(name, repositoryDirectory)` and asks the map whether that key is present. Because `of` normalizes the path, a relative and an absolute spelling of the same directory produce the same key; the name must match exactly. The method performs no explicit null checks: a null path fails inside `of` with a `NullPointerException`, while a null name yields a key with a null component and simply returns false unless an identically null-named entry exists. It is the preferred way for the overlay and change-viewer controllers to decide whether their background load is still running for a given project.

---

## 20. `BackgroundOperationKey` (record)

```java
private record BackgroundOperationKey(String name, Path repositoryDirectory)
```

Private nested record serving as the background-map key. The implicit canonical constructor stores both components directly: it does not reject nulls, does not copy the path and does not normalize it. Normalization is the responsibility of `of`, the factory the registry uses; an entry constructed directly inside the outer class could hold a relative path and would compare unequal to normalized lookups. Record `equals`/`hashCode` consider both components, which makes the key a stable identity for one named operation on one repository while it is registered. The record is not exposed outside the registry.

---

## 21. `of()`

```java
private static BackgroundOperationKey of(String name, Path repositoryDirectory)
```

Constructs the key used for storage and lookup, pairing `name` with `repositoryDirectory.toAbsolutePath().normalize()`. Both `tryAcquireBackground` and `hasActiveBackgroundOperation` route through this method, which is what guarantees that relative and absolute forms of a path match and that `"../"` segments cannot create duplicate entries. The name is passed through verbatim, and neither argument is checked here; a null directory fails with `NullPointerException` from `toAbsolutePath()`.

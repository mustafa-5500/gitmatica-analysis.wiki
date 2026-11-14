# LvcInterruptedOperationPrompts — Software Detailed Design

> **API Documentation:** [LvcInterruptedOperationPrompts.md](./LvcInterruptedOperationPrompts.md)  
> **Source File:** [LvcInterruptedOperationPrompts.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/LvcInterruptedOperationPrompts.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Constructor](#4-constructor)
- [5. `cancelInterruptedNonWorldOperationsOnWorldJoin()`](#5-cancelinterruptednonworldoperationsonworldjoin)
- [6. `cleanupInterruptedNonWorldOperation()`](#6-cleanupinterruptednonworldoperation)
- [7. `isNonWorldMutatingOperation()`](#7-isnonworldmutatingoperation)
- [8. `showCancelledOperationDialog()`](#8-showcancelledoperationdialog)
- [9. `showUnreadableRecoveryDataDialog()`](#9-showunreadablerecoverydatadialog)


## Usage

`GitmaticaWorldLoadListener.onWorldLoadPost` calls `cancelInterruptedNonWorldOperationsOnWorldJoin` on the client thread every time a world finishes loading, passing the `Minecraft` instance. The scan runs synchronously in that callback: it lists the repositories root and reads small journal files, so no task scheduler or tick queue is involved. Only the dialogs are deferred, through `minecraft.execute`, because opening a screen in the middle of the world-load callback would be unsafe. The class has no lifecycle beyond that single call and keeps no state between invocations.

---

## 1. Overview

Gitmatica journals every mutating LVC operation before it starts and deletes the journal when it finishes, so a journal that still exists after a restart records an operation that was interrupted. Some of those operations only rewrite repository data (`INIT`, `SAVE`, `UPDATE_AREAS`); others mutate world blocks and must be offered to the player for recovery. This class handles the first group at world-join time, for every known project at once, because the project screen may never be opened during a session and stale journals would otherwise accumulate forever. The world-mutating group is left untouched here and is instead surfaced by `LvcProjectRecoveryWorkflow` when a project is opened.

The scan is defensive. A missing repositories root is a normal first-run condition and returns silently; an unreadable journal file is quarantined rather than deleted, so a developer can still inspect it; and any other `Exception` during the scan is logged at warn level and aborts the pass without a user-facing error, since failing to clean up must never block playing. Cleanup order matters: for non-`INIT` operations the staging directory is removed before the journal, so a crash between the two steps leaves a journal that is still safe to re-process on the next join.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcInterruptedOperationPrompts.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/gui/LvcInterruptedOperationPrompts.java
skinparam packageStyle rectangle

rectangle "LvcInterruptedOperationPrompts.java" <<FileLevel>> as file_LvcInterruptedOperationPrompts {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcInterruptedOperationPrompts {
    component "LvcInterruptedOperationPrompts.java::<b>LvcInterruptedOperationPrompts()</b>" <<FunctionLevel>> as m_1
    component "LvcInterruptedOperationPrompts.java::<b>cancelInterruptedNonWorldOperationsOnWorldJoin()</b>" <<FunctionLevel>> as m_2
    component "LvcInterruptedOperationPrompts.java::<b>cleanupInterruptedNonWorldOperation()</b>" <<FunctionLevel>> as m_3
    component "LvcInterruptedOperationPrompts.java::<b>isNonWorldMutatingOperation()</b>" <<FunctionLevel>> as m_4
    component "LvcInterruptedOperationPrompts.java::<b>showCancelledOperationDialog()</b>" <<FunctionLevel>> as m_5
    component "LvcInterruptedOperationPrompts.java::<b>showUnreadableRecoveryDataDialog()</b>" <<FunctionLevel>> as m_6
  }
}

cloud "corruptPaths()" as ext_12
cloud "debug()" as ext_10
cloud "delete()" as ext_8
cloud "deleteRecursivelyIfExists()" as ext_5
cloud "displayOperation()" as ext_9
cloud "execute()" as ext_13
cloud "gitLocalDirectory()" as ext_6
cloud "operation()" as ext_4
cloud "quarantineCorruptJournals()" as ext_11
cloud "read()" as ext_3
cloud "reposDirectory()" as ext_1
cloud "resolve()" as ext_7
cloud "warn()" as ext_2

m_2 --> ext_1
m_2 <--> m_3
m_2 --> ext_2
m_2 --> m_5
m_2 --> m_6
m_3 --> ext_3
m_3 --> ext_4
m_3 <--> m_4
m_3 --> ext_5
m_3 --> ext_6
m_3 --> ext_7
m_3 --> ext_8
m_3 --> ext_9
m_3 --> ext_10
m_3 --> ext_11
m_3 --> ext_12
m_3 --> ext_2
m_5 --> ext_13
m_6 --> ext_13
@enduml
```

PlantUML sources: [light theme](LvcInterruptedOperationPrompts_decomposition_light.puml) · [dark theme](LvcInterruptedOperationPrompts_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.gui;
```

```java
import me.arnavpmr.lvc.project.LvcProjectPaths;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.ArrayList;
import java.util.LinkedHashSet;
import java.util.List;
import net.minecraft.client.Minecraft;
import me.arnavpmr.lvc.LvcDiagnostics;
import me.arnavpmr.lvc.storage.LvcChunkStagingStore;
import me.arnavpmr.lvc.task.LvcOperationJournal;
import fi.dy.masa.malilib.gui.GuiBase;
```

- LVC project/storage/task (`LvcProjectPaths`, `LvcChunkStagingStore`, `LvcOperationJournal`)  -  root resolution, recursive staging deletion, and journal reading/deleting/quarantining.
- Java NIO and collections (`Files`, `Path`, `ArrayList`, `LinkedHashSet`, `List`)  -  directory listing, path arithmetic, result accumulation, and ordered deduplication.
- Minecraft (`Minecraft`)  -  game directory, current screen, and the client executor used to open dialogs.
- malilib (`GuiBase`)  -  `openGui` for the notice screens.
- [`LvcDiagnostics`](../LvcDiagnostics.md)  -  debug/warn logging.

---

## 3. Class Declaration

```java
public final class LvcInterruptedOperationPrompts
{
```

`public final` with a private constructor: a stateless utility entry point that the integration listener can call from another package while nothing else can subclass or instantiate it.

---

## 4. Constructor

```java
private LvcInterruptedOperationPrompts()
```

Empty private constructor that enforces the non-instantiable utility design.

---

## 5. `cancelInterruptedNonWorldOperationsOnWorldJoin()`

```java
public static void cancelInterruptedNonWorldOperationsOnWorldJoin(Minecraft minecraft)
```

Resolves the repositories root via `LvcProjectPaths.reposDirectory(minecraft.gameDirectory.toPath())` and returns when `Files.isDirectory` is false. It materializes `Files.list(reposRoot)` inside try-with-resources and calls `cleanupInterruptedNonWorldOperation` for each child, OR-ing the boolean result into `unreadableRecoveryDataCleared` so the flag survives across repositories. A caught `Exception` logs `"Failed to scan interrupted LVC operations on world join: {}"` and returns without showing anything.

After a successful scan, cancelled operations take precedence: if `cancelledOperations` is non-empty, `showCancelledOperationDialog` runs; otherwise the unreadable-data dialog is shown only when `unreadableRecoveryDataCleared` is `true`. When neither condition holds, the world join stays silent.

---

## 6. `cleanupInterruptedNonWorldOperation()`

```java
private static boolean cleanupInterruptedNonWorldOperation(Path repositoryDirectory, List<String> cancelledOperations)
```

Reads the journal through `LvcOperationJournal.read`, returning `false` for `null`, and parses `entry.operation()` with `Operation.valueOf`. If `isNonWorldMutatingOperation` is false, the directory is left alone and `false` is returned. For `INIT`, `LvcChunkStagingStore.deleteRecursivelyIfExists(repositoryDirectory)` removes the half-created repository wholesale, which is safe because the init task performs the same deletion on failure; the journal disappears with the directory. For every other operation, the method deletes `LvcOperationJournal.gitLocalDirectory(repositoryDirectory).resolve(LvcOperationJournal.STAGING_DIRECTORY)` and then calls `LvcOperationJournal.delete(repositoryDirectory)`, which removes the journal, its backups, and temp files.

On success it adds `GuiLvcRecoveryDialog.displayOperation(operation)` to `cancelledOperations` and logs a debug line with the repository, operation name, and phase. A `CorruptJournalException` is retried as `LvcOperationJournal.quarantineCorruptJournals(repositoryDirectory, e.corruptPaths())`; success logs a warn line and returns `true`, while a quarantine failure logs `"Failed to quarantine corrupt LVC operation journal repo='{}' error='{}'"` and returns `false`. Any other exception logs `"Failed to clean interrupted LVC operation for repo='{}': {}"` and returns `false`.

---

## 7. `isNonWorldMutatingOperation()`

```java
private static boolean isNonWorldMutatingOperation(LvcOperationJournal.Operation operation)
```

An explicit comparison against `INIT`, `SAVE`, and `UPDATE_AREAS`. The method is the single policy point deciding which journal operations are silently cancelled on world join versus deferred to the project recovery prompt; adding a new world-mutating operation to the enum leaves it out of this set by default, which is the safe choice.

---

## 8. `showCancelledOperationDialog()`

```java
private static void showCancelledOperationDialog(Minecraft minecraft, List<String> cancelledOperations)
```

Builds `new ArrayList<>(new LinkedHashSet<>(cancelledOperations))` so repeated names appear once and the first-seen order is kept, then joins with `", "`. It selects the singular key `gitmatica.gui.message.lvc_project.interrupted_operation_cancelled` for exactly one entry and the plural key `..._interrupted_operations_cancelled` otherwise, and passes the joined string as the single format argument of the translation. The dialog itself is created inside `minecraft.execute`, parented to `minecraft.gui.screen()`, titled `gitmatica.gui.title.lvc_project.operation_cancelled`, and coloured `0xFFFF5555`.

---

## 9. `showUnreadableRecoveryDataDialog()`

```java
private static void showUnreadableRecoveryDataDialog(Minecraft minecraft)
```

Schedules, again through `minecraft.execute`, a `GuiLvcNoticeDialog` with the same `operation_cancelled` title, the message key `gitmatica.gui.message.lvc_project.recovery_data_unreadable`, and colour `0xFFFF5555`, parented to the current screen and without format arguments. It is the fallback user feedback when journals were quarantined but no operation could be reported as cancelled.

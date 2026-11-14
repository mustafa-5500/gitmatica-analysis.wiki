# GitmaticaWorldLoadListener — Software Detailed Design

> **API Documentation:** [GitmaticaWorldLoadListener.md](./GitmaticaWorldLoadListener.md)  
> **Source File:** [GitmaticaWorldLoadListener.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/integration/litematica/GitmaticaWorldLoadListener.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. `onWorldLoadPre()`](#4-onworldloadpre)
- [5. `onWorldLoadPost()`](#5-onworldloadpost)


## Usage

`GitmaticaInitialization` creates one `GitmaticaWorldLoadListener` during client startup and registers it on `WorldLoadHandler` for both the pre and post phases, so MaLiLib calls it around every client world load and unload, including joining from the main menu and disconnecting. The pre callback runs while the old world is still current and is the only place Gitmatica aborts an operation because of a world unload; the post callback runs after the new world exists and performs journal recovery. Both callbacks execute on the client thread, and the recovery path performs its file scanning synchronously inside the callback before scheduling dialogs with `minecraft.execute`.

---

## 1. Overview

The listener exists so world-bound LVC state cannot outlive its world. `LvcTaskRegistry` tracks a single foreground operation plus background operations and a world epoch; when a world disappears, that state must be aborted and the Litematica task queues must be drained, otherwise stale tasks would keep ticking against a level that no longer exists. The post-phase scan covers the opposite case: journaled operations that were interrupted by an earlier crash or disconnect and are not bound to a world, so they are cancelled on the next world join rather than silently resumed.

The class keeps no fields; it is a stateless adapter whose only job is the two null-guarded delegations. The guards encode the transition direction: a null `worldBefore` means there is nothing to abort, while a non-null `worldBefore` means a world is being left; a non-null `worldAfter` means a world is being entered and recovery should run, while a null `worldAfter` means the client is returning to the menu. All state changes are owned by [`LvcTaskRegistry`](../../task/LvcTaskRegistry.md) (epoch bump, abort cleanup, scheduler drain) and [`LvcInterruptedOperationPrompts`](../../gui/LvcInterruptedOperationPrompts.md) (journal scan, staging deletion, quarantine, dialogs), which keeps this class free of policy and easy to audit.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `GitmaticaWorldLoadListener.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/integration/litematica/GitmaticaWorldLoadListener.java
skinparam packageStyle rectangle

rectangle "GitmaticaWorldLoadListener.java" <<FileLevel>> as file_GitmaticaWorldLoadListener {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_GitmaticaWorldLoadListener {
    component "GitmaticaWorldLoadListener.java::<b>onWorldLoadPost()</b>" <<FunctionLevel>> as m_1
    component "GitmaticaWorldLoadListener.java::<b>onWorldLoadPre()</b>" <<FunctionLevel>> as m_2
  }
}

cloud "abortActiveOperationForWorldUnload()" as ext_2
cloud "cancelInterruptedNonWorldOperationsOnWorldJoin()" as ext_1

m_1 --> ext_1
m_2 --> ext_2
@enduml
```

PlantUML sources: [light theme](GitmaticaWorldLoadListener_decomposition_light.puml) · [dark theme](GitmaticaWorldLoadListener_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.integration.litematica;
```

```java
import javax.annotation.Nullable;

import net.minecraft.client.Minecraft;
import net.minecraft.client.multiplayer.ClientLevel;

import fi.dy.masa.malilib.interfaces.IWorldLoadListener;
import me.arnavpmr.lvc.gui.LvcInterruptedOperationPrompts;
import me.arnavpmr.lvc.task.LvcTaskRegistry;
```

- `javax.annotation.Nullable`  -  documents that either side of the transition may be absent.
- `Minecraft`, `ClientLevel`  -  the client instance passed to `minecraft.execute` and the world references used only for null checks.
- `IWorldLoadListener`  -  the MaLiLib callback contract implemented by both methods.
- `LvcInterruptedOperationPrompts`, `LvcTaskRegistry`  -  the abort and recovery collaborators that hold the actual logic.

---

## 3. Class Declaration

```java
final class GitmaticaWorldLoadListener implements IWorldLoadListener
{
```

Package-private and `final`: only `GitmaticaInitialization` in the same package constructs it, and it is not exposed as API. It implements MaLiLib's `IWorldLoadListener` and adds no state of its own.

---

## 4. `onWorldLoadPre()`

```java
public void onWorldLoadPre(
        @Nullable ClientLevel worldBefore,
        @Nullable ClientLevel worldAfter,
        Minecraft minecraft)
```

Guards on `worldBefore != null` and then delegates to `LvcTaskRegistry.abortActiveOperationForWorldUnload()`. That call synchronizes on the registry, sets `worldUnloadInProgress`, increments the world epoch, detaches the active operation and its abort cleanup, clears all background operation handles, runs the cleanup callback if one was registered, and then removes LVC tasks from the client and server `TaskScheduler`s through [`GitmaticaTaskSchedulers`](./task/GitmaticaTaskSchedulers.md). The listener itself performs no cleanup and reads neither `worldAfter` nor `minecraft`; when `worldBefore` is null it returns immediately, so a first join from the main menu does not bump the epoch.

---

## 5. `onWorldLoadPost()`

```java
public void onWorldLoadPost(
        @Nullable ClientLevel worldBefore,
        @Nullable ClientLevel worldAfter,
        Minecraft minecraft)
```

Guards on `worldAfter != null` and then calls `LvcInterruptedOperationPrompts.cancelInterruptedNonWorldOperationsOnWorldJoin(minecraft)`. That routine resolves the LVC repositories directory from `minecraft.gameDirectory`, lists every repository directory, and reads each operation journal; it returns without work when the repositories root does not exist. For a journaled `SAVE` or `UPDATE_AREAS` operation it deletes the git-local staging directory and then the journal, while a journaled `INIT` causes the whole partially created repository directory to be deleted; each cancelled operation is recorded for the notice, corrupt journals are quarantined and recorded as unreadable recovery data, and a notice dialog is opened from the client thread via `minecraft.execute`. The listener does not inspect `worldBefore` and adds no error handling of its own; the prompt routine catches and logs scan failures.

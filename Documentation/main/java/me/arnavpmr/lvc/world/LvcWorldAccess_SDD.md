# LvcWorldAccess — Software Detailed Design

> **API Documentation:** [LvcWorldAccess.md](./LvcWorldAccess.md)  
> **Source File:** [LvcWorldAccess.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/world/LvcWorldAccess.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Constructor](#4-constructor)
- [5. `resolveSemanticCaptureWorld()`](#5-resolvesemanticcaptureworld)
- [6. `resolveSemanticRestoreWorld()`](#6-resolvesemanticrestoreworld)
- [7. `runOnSemanticCaptureWorld()`](#7-runonsemanticcaptureworld)
- [8. `unwrapSemanticCaptureException()`](#8-unwrapsemanticcaptureexception)


## Usage

GUI workflows and `LvcSemanticProjectOperations` call this class immediately before semantic repository work so that captures read the integrated server's level and restores run on a level they are allowed to modify. `runOnSemanticCaptureWorld` then blocks the calling thread until the submitted server work finishes, so a client-thread caller cannot proceed with the action's result before the server has produced it. The class never stores state, has no lifecycle, and is not thread-confined itself  -  only the `MinecraftServer.submit` path imposes a thread boundary.

---

## 1. Overview

`LvcWorldAccess` is the single place that knows how Gitmatica obtains world authority. Semantic captures prefer the integrated server's `ServerLevel` because block entities and entities are authoritative there, while semantic restores must not write through a client level at all; both policies are implemented here so individual GUI workflows and tasks cannot drift apart. The class also owns the thread hop: because chunk access and block mutation are only safe on the server thread, `runOnSemanticCaptureWorld` submits work to `MinecraftServer` and waits for it when the resolved level is a `ServerLevel` and the caller is off-thread.

Nested types:
- `SemanticWorldAction<T>`  -  functional interface for world-bound work; its single method `run(Level captureWorld) throws Exception` lets file and JGit exceptions escape to the caller of `runOnSemanticCaptureWorld`. `T` is the action's result type.

---

## Decomposition Diagram

Function-level call decomposition for `LvcWorldAccess.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/world/LvcWorldAccess.java
skinparam packageStyle rectangle

rectangle "LvcWorldAccess.java" <<FileLevel>> as file_LvcWorldAccess {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcWorldAccess {
    component "LvcWorldAccess.java::<b>LvcWorldAccess()</b>" <<FunctionLevel>> as m_1
    component "LvcWorldAccess.java::<b>resolveSemanticCaptureWorld()</b>" <<FunctionLevel>> as m_2
    component "LvcWorldAccess.java::<b>resolveSemanticRestoreWorld()</b>" <<FunctionLevel>> as m_3
    component "LvcWorldAccess.java::<b>runOnSemanticCaptureWorld()</b>" <<FunctionLevel>> as m_4
    component "LvcWorldAccess.java::<b>unwrapSemanticCaptureException()</b>" <<FunctionLevel>> as m_5
  }
}

cloud "LvcUserActionException()" as ext_2
cloud "getInstance()" as ext_1
cloud "run()" as ext_3

m_2 --> ext_1
m_3 --> ext_1
m_3 --> ext_2
m_4 --> ext_3
m_4 <--> m_5
@enduml
```

PlantUML sources: [light theme](LvcWorldAccess_decomposition_light.puml) · [dark theme](LvcWorldAccess_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.world;
```

```java
import java.io.IOException;
import java.util.concurrent.CompletionException;
import java.util.concurrent.ExecutionException;
import net.minecraft.client.Minecraft;
import net.minecraft.server.MinecraftServer;
import net.minecraft.server.level.ServerLevel;
import net.minecraft.world.level.Level;
import me.arnavpmr.lvc.LvcUserActionException;
```

- `java.io.IOException`  -  reported when the wait is interrupted or the task fails with a non-`Exception` `Throwable`.
- `java.util.concurrent.CompletionException`, `ExecutionException`  -  transport and unwrapping of failures raised by the submitted server task.
- `Minecraft`, `MinecraftServer`, `ServerLevel`, `Level`  -  integrated-server lookup, dimension resolution, and world typing.
- `LvcUserActionException`  -  user-facing `NO_AUTHORITATIVE_WORLD` failures when no writable server level exists.

---

## 3. Class Declaration

```java
public final class LvcWorldAccess
{
```

`final` with only static members and a private constructor: the class is a non-instantiable, non-extensible utility holder. Its one nested type is the `SemanticWorldAction` functional interface.

---

## 4. Constructor

```java
private LvcWorldAccess()
```

Empty private constructor whose only purpose is to block instantiation of the utility class; it performs no initialization and has no side effects.

---

## 5. `resolveSemanticCaptureWorld()`

```java
public static Level resolveSemanticCaptureWorld(Level currentWorld)
```

Reads `Minecraft.getInstance()` and returns `currentWorld` immediately when `hasSingleplayerServer()` is `false`. Otherwise it fetches `getSingleplayerServer()`, returns `currentWorld` if that handle is null, and calls `server.getLevel(currentWorld.dimension())`; the server level is returned when present, and `currentWorld` again when the dimension is not loaded on the server. The method only reads these handles, so it loads no chunks and declares no checked exceptions.

---

## 6. `resolveSemanticRestoreWorld()`

```java
public static Level resolveSemanticRestoreWorld(Level currentWorld) throws IOException
```

The fast path returns `currentWorld` when it already is a `ServerLevel`, which covers callers that run on the server thread. Otherwise the method requires `hasSingleplayerServer()`, a non-null `getSingleplayerServer()`, and a non-null `server.getLevel(currentWorld.dimension())`; each missing step throws `LvcUserActionException(Reason.NO_AUTHORITATIVE_WORLD, message)` with the messages `"Semantic LVC world writes require singleplayer or integrated-server authority"`, `"Semantic LVC world writes require an integrated server"`, and `"Current world dimension is not available on the integrated server"` respectively. The declared `IOException` exists because `LvcUserActionException` extends it, so callers can catch the superclass without knowing the concrete reason.

---

## 7. `runOnSemanticCaptureWorld()`

```java
public static <T> T runOnSemanticCaptureWorld(Level captureWorld, SemanticWorldAction<T> action) throws Exception
```

When `captureWorld` is a `ServerLevel` whose `getServer()` reports `!isSameThread()`, the method calls `server.submit(...).get()` and blocks the calling thread; the submitted lambda runs `action.run(serverLevel)` and wraps any `Exception` in `CompletionException` so it survives the future. `InterruptedException` re-sets the thread's interrupt flag and is converted to `IOException("Interrupted while waiting for server-authoritative LVC capture", e)`; `ExecutionException` is handed to `unwrapSemanticCaptureException`, whose result is thrown. When the caller is already on the server thread or the level is not a `ServerLevel`, the action runs inline on the current thread and its exceptions propagate directly.

---

## 8. `unwrapSemanticCaptureException()`

```java
private static Exception unwrapSemanticCaptureException(Throwable throwable)
```

Strips one `CompletionException` wrapper when the argument is a `CompletionException` with a cause, then classifies the unwrapped cause: `RuntimeException` and `Error` are thrown immediately, other `Exception` instances are returned so the caller can `throw` them, and anything else is wrapped as `new IOException("Server-authoritative LVC capture failed", cause)`. Only one wrapper layer is removed, so a doubly wrapped `CompletionException` is rethrown as a runtime exception rather than unwrapped further.

# LvcGuiMessages — Software Detailed Design

> **API Documentation:** [LvcGuiMessages.md](./LvcGuiMessages.md)  
> **Source File:** [LvcGuiMessages.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/LvcGuiMessages.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `show()`](#6-show)
- [7. `renderInGameMessages()`](#7-renderingamemessages)
- [8. `showTaskError()` (Exception)](#8-showtaskerror-exception)
- [9. `showTaskError()` (Exception, boolean)](#9-showtaskerror-exception-boolean)
- [10. `showUnloadedTrackedChunks()`](#10-showunloadedtrackedchunks)
- [11. `screenName()`](#11-screenname)
- [12. `rawSummary()`](#12-rawsummary)
- [13. `messageBoxWidth()`](#13-messageboxwidth)
- [14. `wrapMessages()`](#14-wrapmessages)
- [15. `renderedMessagesHeight()`](#15-renderedmessagesheight)
- [16. `CenteredMessage`](#16-centeredmessage)
- [17. `hasExpired()`](#17-hasexpired)
- [18. `wrap()`](#18-wrap)
- [19. `RenderedMessage`](#19-renderedmessage)
- [20. `height()`](#20-height)
- [21. `renderAt()`](#21-renderat)


## Usage

`LvcGuiMessages` sits between Gitmatica's workflows and the screen/HUD. Every workflow and controller (`LvcVersionWorkflow`, `LvcCheckoutWorkflow`, `LvcMergeWorkflow`, `LvcProjectRecoveryWorkflow`, `LvcVerifierStartWorkflow`, `GuiLvcProjectBrowser`, `GuiLvcProjectController`) calls `showTaskError`/`showUnloadedTrackedChunks` from task callbacks and screen handlers, and `show` for direct notifications; the HUD side is driven by `GitmaticaHudRenderer.onExtractGuiOverlayPost`, which calls `renderInGameMessages` during the Litematica overlay render pass. The type is stateless apart from the static message queue, has no lifecycle, and must be used on the client thread: the queue is an unsynchronised `ArrayList` and rendering reads the malilib `GuiUtils`/`GuiContext` state.

---

## 1. Overview

The class owns the two delivery paths for a user message. When the open screen implements malilib's `IMessageConsumer` (the project manager, editor and browser screens do, since they extend malilib list/manager bases), the message is handed to that screen with `addMessage` so it appears in the screen's own message area. When the open screen does not implement the interface — or no screen is open — the message is queued as a `CenteredMessage` and drawn as a translucent centred box over the world by `renderInGameMessages`, which the HUD renderer calls every frame.

Its other responsibility is turning raw exceptions into friendly text. `showTaskError` maps an `LvcFriendlyErrors.Operation` plus the thrown exception through `LvcFriendlyErrors.message`, logs the full diagnostic tuple (operation, caller-supplied fallback key, expected flag, reason, resolved key, raw `class: message`) at warn level, and displays only the friendly key and arguments. `showUnloadedTrackedChunks` reuses that path by synthesising a `LvcUserActionException` with `Reason.TRACKED_CHUNK_UNLOADED`, so preflight failures caused by unloaded tracked chunks reach the same guidance text.

Layout is computed from the scaled window each frame: width is clamped between an effective 40 px floor and `MAX_MESSAGE_BOX_WIDTH` with a `SCREEN_MARGIN` right-edge reservation, height is the sum of the wrapped line blocks plus padding, and the box is centred. The queue is only pruned while rendering, so entries added while a screen is open stay pending until the HUD renders again and are dropped at that point if already expired.

Nested types:

- `CenteredMessage` (private record)  -  queued message state: `type`, `displayTimeMs`, `createdAtMs`, `translationKey`, `args`; methods `hasExpired(long)` and `wrap(int)`.
- `RenderedMessage` (private record)  -  translated and wrapped output: `type` and `lines`; methods `height()` and `renderAt(GuiContext, int, int)`.

---

## Decomposition Diagram

Function-level call decomposition for `LvcGuiMessages.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/gui/LvcGuiMessages.java
skinparam packageStyle rectangle

rectangle "LvcGuiMessages.java" <<FileLevel>> as file_LvcGuiMessages {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcGuiMessages {
    component "LvcGuiMessages.java::<b>CenteredMessage()</b>" <<FunctionLevel>> as m_1
    component "LvcGuiMessages.java::<b>LvcGuiMessages()</b>" <<FunctionLevel>> as m_2
    component "LvcGuiMessages.java::<b>RenderedMessage()</b>" <<FunctionLevel>> as m_3
    component "LvcGuiMessages.java::<b>hasExpired()</b>" <<FunctionLevel>> as m_4
    component "LvcGuiMessages.java::<b>height()</b>" <<FunctionLevel>> as m_5
    component "LvcGuiMessages.java::<b>messageBoxWidth()</b>" <<FunctionLevel>> as m_6
    component "LvcGuiMessages.java::<b>rawSummary()</b>" <<FunctionLevel>> as m_7
    component "LvcGuiMessages.java::<b>renderAt()</b>" <<FunctionLevel>> as m_8
    component "LvcGuiMessages.java::<b>renderInGameMessages()</b>" <<FunctionLevel>> as m_9
    component "LvcGuiMessages.java::<b>renderedMessagesHeight()</b>" <<FunctionLevel>> as m_10
    component "LvcGuiMessages.java::<b>screenName()</b>" <<FunctionLevel>> as m_11
    component "LvcGuiMessages.java::<b>show()</b>" <<FunctionLevel>> as m_12
    component "LvcGuiMessages.java::<b>showTaskError()</b>" <<FunctionLevel>> as m_13
    component "LvcGuiMessages.java::<b>showUnloadedTrackedChunks()</b>" <<FunctionLevel>> as m_14
    component "LvcGuiMessages.java::<b>wrap()</b>" <<FunctionLevel>> as m_15
    component "LvcGuiMessages.java::<b>wrapMessages()</b>" <<FunctionLevel>> as m_16
  }
}

cloud "LvcUserActionException()" as ext_7
cloud "args()" as ext_6
cloud "debug()" as ext_1
cloud "displayName()" as ext_8
cloud "expected()" as ext_4
cloud "message()" as ext_2
cloud "reason()" as ext_5
cloud "warn()" as ext_3

m_1 <--> m_4
m_1 <--> m_15
m_1 <--> m_3
m_3 <--> m_5
m_3 <--> m_8
m_9 <--> m_4
m_9 <--> m_6
m_9 <--> m_16
m_9 <--> m_10
m_9 <--> m_8
m_10 <--> m_5
m_12 --> ext_1
m_12 <--> m_11
m_12 <--> m_1
m_13 --> ext_2
m_13 --> ext_3
m_13 --> ext_4
m_13 --> ext_5
m_13 <--> m_7
m_13 --> m_12
m_13 --> ext_6
m_14 --> m_13
m_14 --> ext_7
m_14 --> ext_8
m_15 <--> m_3
m_16 <--> m_15
@enduml
```

PlantUML sources: [light theme](LvcGuiMessages_decomposition_light.puml) · [dark theme](LvcGuiMessages_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.gui;
```

```java
import java.util.ArrayList;
import java.util.List;
import net.minecraft.client.gui.screens.Screen;
import me.arnavpmr.lvc.LvcDiagnostics;
import me.arnavpmr.lvc.LvcFriendlyErrors;
import me.arnavpmr.lvc.LvcUserActionException;
import fi.dy.masa.malilib.gui.GuiBase;
import fi.dy.masa.malilib.gui.Message.MessageType;
import fi.dy.masa.malilib.gui.interfaces.IMessageConsumer;
import fi.dy.masa.malilib.render.GuiContext;
import fi.dy.masa.malilib.render.RenderUtils;
import fi.dy.masa.malilib.util.GuiUtils;
import fi.dy.masa.malilib.util.StringUtils;
```

- Collections (`ArrayList`, `List`)  -  the static HUD queue and the per-frame wrapped list.
- Minecraft/malilib GUI (`Screen`, `GuiBase`, `IMessageConsumer`, `GuiUtils`, `GuiContext`, `RenderUtils`)  -  current-screen detection, message routing, scaled window size, background box drawing.
- Text (`StringUtils`)  -  translation, line splitting, font height, and string drawing.
- Gitmatica error mapping (`LvcDiagnostics`, `LvcFriendlyErrors`, `LvcUserActionException`)  -  logging and conversion of failures into user-facing keys.

---

## 3. Class Declaration

```java
public final class LvcGuiMessages
{
```

`final` with a private constructor: a static utility holder with no extension point. It implements no interface and is never registered; the HUD renderer calls it statically.

---

## 4. Instance Fields

```java
private static final int MESSAGE_LIFETIME_MS;
private static final int MAX_MESSAGE_BOX_WIDTH;
private static final int MIN_MESSAGE_BOX_WIDTH;
private static final int SCREEN_MARGIN;
private static final int BOX_PADDING;
private static final int MESSAGE_GAP;
private static final int MESSAGE_HEIGHT_EXTRA;
private static final int BACKGROUND_COLOR;
private static final List<CenteredMessage> IN_GAME_MESSAGES;
```

| Field | Type | Description |
|-------|------|-------------|
| `MESSAGE_LIFETIME_MS` | `int` | `5000`; lifetime passed to `IMessageConsumer.addMessage` and stored in each queued `CenteredMessage`. |
| `MAX_MESSAGE_BOX_WIDTH` | `int` | `400`; ceiling for the HUD box width. |
| `MIN_MESSAGE_BOX_WIDTH` | `int` | `160`; if the available width is below this the box uses the available width rather than this value, which keeps the box inside narrow windows. |
| `SCREEN_MARGIN` | `int` | `40`; pixels subtracted from the scaled width before clamping. |
| `BOX_PADDING` | `int` | `10`; inset from box border to text on both axes, and the basis for the wrap width. |
| `MESSAGE_GAP` | `int` | `3`; added to the returned Y after each message in `renderAt`. |
| `MESSAGE_HEIGHT_EXTRA` | `int` | `5`; added to each message block height to space consecutive entries. |
| `BACKGROUND_COLOR` | `int` | `0xA0000000`; ARGB fill for the HUD box, translucent black. |
| `IN_GAME_MESSAGES` | `List<CenteredMessage>` | Static, mutable, unsynchronised queue; appended by `show` and pruned by `renderInGameMessages`. Entries queued while a screen is open stay pending until the next HUD render pass, which drops them once expired. |

---

## 5. Constructor

```java
private LvcGuiMessages()
```

Empty private constructor that makes the utility class non-instantiable. No state is initialised here; the static queue is created at class initialisation.

---

## 6. `show()`

```java
public static void show(MessageType type, String translationKey, Object... args)
```

Logs `"LVC user message routed type={} key={} currentScreen={}"` with the screen name from `screenName`, then branches on the current screen. If `GuiUtils.getCurrentScreen()` is an `IMessageConsumer`, the message goes straight to `addMessage(type, MESSAGE_LIFETIME_MS, translationKey, args)` and is not queued. Otherwise a `CenteredMessage` is appended with `MESSAGE_LIFETIME_MS`, `System.currentTimeMillis()`, the key, and `args.clone()`; the clone protects the queued entry from later mutation by the caller. There is no size cap, so a message flood without HUD rendering grows the list until the next render pass prunes it.

---

## 7. `renderInGameMessages()`

```java
public static void renderInGameMessages(GuiContext ctx)
```

Early-returns on an empty queue, then prunes expired entries with `removeIf` against a single `System.currentTimeMillis()` sample. It returns again — after pruning, before drawing — when a screen is open or `ctx.mc().gui.hud.isHidden()` is true, which is why in-game messages are suppressed while a GUI is open and while the HUD is hidden. Otherwise it computes `boxWidth = messageBoxWidth()`, wraps with `wrapMessages`, adds `BOX_PADDING * 2` to `renderedMessagesHeight` for the box height, centres the box on `GuiUtils.getScaledWindowWidth/Height`, fills it with `RenderUtils.drawRect(..., BACKGROUND_COLOR)`, and iterates the messages, threading each `renderAt` return value into the next call's Y.

---

## 8. `showTaskError()` (Exception)

```java
public static void showTaskError(LvcFriendlyErrors.Operation operation, String fallbackKey, Exception error)
```

One-line delegation to the four-argument overload with `mayNeedRecovery = false`. It exists so the common "nothing was half-applied" call sites stay readable; behaviour is otherwise identical.

---

## 9. `showTaskError()` (Exception, boolean)

```java
public static void showTaskError(LvcFriendlyErrors.Operation operation, String fallbackKey, Exception error,
                                 boolean mayNeedRecovery)
```

Calls `LvcFriendlyErrors.message(operation, error, mayNeedRecovery)` and logs a warning with `operation`, `fallbackKey`, `message.expected()`, `message.reason()`, `message.translationKey()` and `rawSummary(error)`; the raw text is intentionally kept in the log because the friendly key hides it. It then calls `show(MessageType.ERROR, message.translationKey(), message.args())`, so the message inherits the screen/HUD routing of `show`. `fallbackKey` is never displayed — it only ties the log line to the caller's error constant — and the exception itself is not rethrown.

---

## 10. `showUnloadedTrackedChunks()`

```java
public static void showUnloadedTrackedChunks(LvcFriendlyErrors.Operation operation, String fallbackKey,
                                             int unknownChunks)
```

Builds a new `LvcUserActionException` with `Reason.TRACKED_CHUNK_UNLOADED` and the technical message `operation.displayName() + " preflight found unloaded or unreadable tracked chunks: " + unknownChunks`, then forwards it to the three-argument `showTaskError`. The wrapper is what lets `LvcFriendlyErrors` map the failure through the tracked-chunk reason instead of falling back to a generic operation failure; the count itself survives only in the log summary.

---

## 11. `screenName()`

```java
private static String screenName(Screen screen)
```

Pure helper for the debug line in `show`: `"<none>"` when the screen is null, otherwise `getClass().getSimpleName()`. Keeping it null-safe means `show` can log before any screen exists, which is exactly the HUD case.

---

## 12. `rawSummary()`

```java
private static String rawSummary(Exception error)
```

Returns `error.getClass().getName()` when `getMessage()` is null or blank, otherwise `class + ": " + message`. It is only called from the `showTaskError` warning and deliberately does no truncation or stack-trace formatting.

---

## 13. `messageBoxWidth()`

```java
private static int messageBoxWidth()
```

Reads `GuiUtils.getScaledWindowWidth()`, subtracts `SCREEN_MARGIN` with a floor of 40, and returns that value directly when it is below `MIN_MESSAGE_BOX_WIDTH`; otherwise returns `min(MAX_MESSAGE_BOX_WIDTH, availableWidth)`. The result therefore grows with the window up to 400 px and shrinks only when the window is narrower than 200 px.

---

## 14. `wrapMessages()`

```java
private static List<RenderedMessage> wrapMessages(int boxWidth)
```

Computes `lineWidth = max(20, boxWidth - BOX_PADDING * 2)` so the padding can never produce a non-positive wrap width, then maps every queued `CenteredMessage` through `wrap(lineWidth)` into a fresh list. The queue itself is not modified here; pruning happened earlier in `renderInGameMessages`.

---

## 15. `renderedMessagesHeight()`

```java
private static int renderedMessagesHeight(List<RenderedMessage> renderedMessages)
```

Accumulates `height()` over the list and returns the sum, which the caller inflates with padding to get the box height. Returns `0` for an empty list, although the caller has already ensured the list is non-empty.

---

## 16. `CenteredMessage`

```java
private record CenteredMessage(MessageType type, long displayTimeMs, long createdAtMs, String translationKey, Object[] args)
```

Nested record representing one queued message. The canonical constructor does no validation or copying — `show` supplies the timestamp and the cloned arguments — and the record is immutable, so pruning is a pure list operation. The `args` array is technically mutable, which is why `show` clones on enqueue.

---

## 17. `hasExpired()`

```java
private boolean hasExpired(long currentTimeMs)
```

Returns `currentTimeMs > this.createdAtMs + this.displayTimeMs`. Using `>` rather than `>=` means a message survives through its deadline millisecond; the single `now` sample per render pass keeps all entries consistent within a frame.

---

## 18. `wrap()`

```java
private RenderedMessage wrap(int maxLineWidth)
```

Creates a line list, calls `StringUtils.splitTextToLines(lines, StringUtils.translate(this.translationKey, this.args), maxLineWidth)`, and wraps the result together with `this.type` into a `RenderedMessage`. Translation happens here rather than at enqueue time so the text always uses the player's current language, and the split honours the width in scaled pixels.

---

## 19. `RenderedMessage`

```java
private record RenderedMessage(MessageType type, List<String> lines)
```

Nested record holding display-ready lines. It is produced per frame and discarded, so it holds no timestamps. `lines` is the list allocated inside `wrap` and passed to `splitTextToLines`; the record does not copy or validate it.

---

## 20. `height()`

```java
private int height()
```

Returns `this.lines.size() * (StringUtils.getFontHeight() + 1) - 1 + MESSAGE_HEIGHT_EXTRA`. The `- 1` removes the separator step that would otherwise be counted after the last line, and `MESSAGE_HEIGHT_EXTRA` makes the block slightly taller than the raw text so consecutive messages do not touch when the box is sized from this value.

---

## 21. `renderAt()`

```java
private int renderAt(GuiContext ctx, int x, int y)
```

Reads `this.type.getFormatting()` once, then for each line calls `StringUtils.drawString(ctx, x, y, 0xFFFFFFFF, formatting + line + GuiBase.TXT_RST)` and advances `y` by `StringUtils.getFontHeight() + 1`. The reset suffix stops colour codes inside a translation (or in a raw exception message) from tinting the following lines or the HUD. It returns `y + MESSAGE_GAP`, which the caller uses as the next message's top edge.

# LvcGuiMessages

> **Software Detailed Documentation:** [LvcGuiMessages_SDD.md](./LvcGuiMessages_SDD.md)  
> **Source File:** [LvcGuiMessages.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/LvcGuiMessages.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [LvcGuiMessages (Constructor)](#lvcguimessages-constructor)
- [show](#show)
- [renderInGameMessages](#renderingamemessages)
- [showTaskError (Exception)](#showtaskerror-exception)
- [showTaskError (Exception, boolean)](#showtaskerror-exception-boolean)
- [showUnloadedTrackedChunks](#showunloadedtrackedchunks)
- [screenName](#screenname)
- [rawSummary](#rawsummary)
- [messageBoxWidth](#messageboxwidth)
- [wrapMessages](#wrapmessages)
- [renderedMessagesHeight](#renderedmessagesheight)
- [CenteredMessage](#centeredmessage)
- [hasExpired](#hasexpired)
- [wrap](#wrap)
- [RenderedMessage](#renderedmessage)
- [height](#height)
- [renderAt](#renderat)
- [See Also](#see-also)


## Usage

`LvcGuiMessages` is the single reporting channel for user-facing Gitmatica messages. Workflows, controllers and task callbacks (for example `LvcVersionWorkflow`, `LvcCheckoutWorkflow`, `GuiLvcProjectBrowser`) call `show` or `showTaskError` with a translation key and arguments, and the type routes the message to the current screen when that screen implements `IMessageConsumer`, otherwise it queues the message for the HUD. The queued messages are drawn by `renderInGameMessages`, which the Litematica overlay renderer `GitmaticaHudRenderer` invokes from `onExtractGuiOverlayPost`. Callers only need a client-side thread; the type keeps no task state, and a message queued for the HUD survives screen closes until its 5000 ms lifetime elapses.

---

## Decomposition Diagram

Function-level call decomposition for `LvcGuiMessages.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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

## Fields

- `MESSAGE_LIFETIME_MS` (`int`)  -  `5000`; lifetime of every message, both the malilib screen message and the HUD queue entry.
- `MAX_MESSAGE_BOX_WIDTH` (`int`)  -  `400`; upper bound for the HUD message box width in scaled pixels.
- `MIN_MESSAGE_BOX_WIDTH` (`int`)  -  `160`; below this available width the box shrinks to the available width instead of being clamped up.
- `SCREEN_MARGIN` (`int`)  -  `40`; number of scaled pixels reserved at the right edge of the window.
- `BOX_PADDING` (`int`)  -  `10`; padding between the HUD box border and its text, used on both axes.
- `MESSAGE_GAP` (`int`)  -  `3`; vertical gap appended after every rendered message.
- `MESSAGE_HEIGHT_EXTRA` (`int`)  -  `5`; extra height added to each message so consecutive entries do not touch.
- `BACKGROUND_COLOR` (`int`)  -  `0xA0000000`; translucent black fill of the HUD message box.
- `IN_GAME_MESSAGES` (`List<CenteredMessage>`)  -  `new ArrayList<>()`; mutable, unsynchronised queue of messages waiting to be drawn on the HUD. Entries are appended by `show` and removed by `renderInGameMessages` once expired.

---

## LvcGuiMessages (Constructor)

### Signature
```java
private LvcGuiMessages()
```

### Description
Private no-op constructor that keeps the static utility class non-instantiable.

### Parameters
None.

### Returns
`LvcGuiMessages` instance.

---

## show

### Signature
```java
public static void show(MessageType type, String translationKey, Object... args)
```

### Description
Delivers one message. It logs the routing decision at debug level, then, if the current screen from `GuiUtils.getCurrentScreen()` implements `IMessageConsumer`, forwards to `messageConsumer.addMessage(type, MESSAGE_LIFETIME_MS, translationKey, args)` so malilib renders it inside the screen. Otherwise it appends a `CenteredMessage` to `IN_GAME_MESSAGES` with the current time and a defensive `args.clone()`, so later mutation of the caller's array cannot change the queued text.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `type` | `MessageType` | Severity/colouration supplied by malilib (`INFO`, `SUCCESS`, `ERROR`, ...). |
| `translationKey` | `String` | Translation key or literal text; translated later with `StringUtils.translate`. |
| `args` | `Object...` | Format arguments for the translation; copied before queueing. |

### Returns
`void`

---

## renderInGameMessages

### Signature
```java
public static void renderInGameMessages(GuiContext ctx)
```

### Description
Draws the queued HUD messages and prunes expired ones. It returns immediately when the queue is empty, then removes entries where `hasExpired(now)` holds. If a screen is open or the HUD is hidden (`ctx.mc().gui.hud.isHidden()`), it returns after pruning so nothing is drawn behind a GUI. Otherwise it computes the box width, wraps all messages, sizes and centres the box on the scaled window, fills it with `BACKGROUND_COLOR`, and draws each message top-down inside the padding, advancing the text Y by each message's returned value.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `ctx` | `GuiContext` | Malilib render context providing the font renderer, `drawRect`/`drawString` targets, and the client/HUD handle. |

### Returns
`void`

---

## showTaskError (Exception)

### Signature
```java
public static void showTaskError(LvcFriendlyErrors.Operation operation, String fallbackKey, Exception error)
```

### Description
Convenience overload that calls the four-argument variant with `mayNeedRecovery = false`. Use it for failures that cannot have left a half-applied operation behind.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `operation` | `LvcFriendlyErrors.Operation` | Operation whose user-facing name and expected-failure mapping drive the message. |
| `fallbackKey` | `String` | Diagnostic-only translation key recorded in the warning log; it is not displayed. |
| `error` | `Exception` | Failure to classify; must be non-null because `rawSummary` dereferences it. |

### Returns
`void`

---

## showTaskError (Exception, boolean)

### Signature
```java
public static void showTaskError(LvcFriendlyErrors.Operation operation, String fallbackKey, Exception error,
                                 boolean mayNeedRecovery)
```

### Description
Maps an operation failure to a friendly translation key with `LvcFriendlyErrors.message(operation, error, mayNeedRecovery)` and displays it as `MessageType.ERROR`. Before showing, it logs a warning containing the operation, the otherwise-unused `fallbackKey`, whether the mapping was `expected`, its `reason`, the resolved `friendlyKey`, and a raw summary of the exception, so support logs keep the original detail that the friendly text omits.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `operation` | `LvcFriendlyErrors.Operation` | Operation that failed; may be a workflow-specific value such as `CHECKOUT_BRANCH`. |
| `fallbackKey` | `String` | Translation key recorded in the log only, for correlating the call site. |
| `error` | `Exception` | Failure whose message and class are summarised and mapped. |
| `mayNeedRecovery` | `boolean` | Allows the mapper to select a recovery-oriented message when the failure may have interrupted the operation. |

### Returns
`void`

---

## showUnloadedTrackedChunks

### Signature
```java
public static void showUnloadedTrackedChunks(LvcFriendlyErrors.Operation operation, String fallbackKey,
                                             int unknownChunks)
```

### Description
Reports a preflight failure caused by tracked chunks that are unloaded or unreadable. It synthesises a `LvcUserActionException` with `LvcUserActionException.Reason.TRACKED_CHUNK_UNLOADED` and a message built from `operation.displayName()` plus the chunk count, then hands it to `showTaskError(operation, fallbackKey, error)`, so the user sees the friendly tracked-chunk guidance instead of a raw count.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `operation` | `LvcFriendlyErrors.Operation` | Operation whose preflight failed; its display name prefixes the technical message. |
| `fallbackKey` | `String` | Diagnostic-only key forwarded to the log. |
| `unknownChunks` | `int` | Number of tracked chunks that could not be read; embedded in the technical message. |

### Returns
`void`

---

## screenName

### Signature
```java
private static String screenName(Screen screen)
```

### Description
Returns `"<none>"` for a null screen, otherwise the screen's simple class name. Used only for the debug line in `show`, because this class runs on the client thread and logging the full class name keeps the log readable.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `screen` | `Screen` | Current screen, possibly `null`. |

### Returns
`String`  -  simple class name or the literal `"<none>"`.

---

## rawSummary

### Signature
```java
private static String rawSummary(Exception error)
```

### Description
Builds the `class: message` summary used in the failure log. When `getMessage()` is null or blank it returns only `error.getClass().getName()`, which keeps log lines stable for exception types without messages.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `error` | `Exception` | Exception to summarise; must be non-null. |

### Returns
`String`  -  fully qualified class name, optionally followed by `": "` and the message.

---

## messageBoxWidth

### Signature
```java
private static int messageBoxWidth()
```

### Description
Computes the HUD box width from the scaled window width. The available width is `max(40, scaledWidth - SCREEN_MARGIN)`; if that is below `MIN_MESSAGE_BOX_WIDTH` the available width is returned unchanged, otherwise the result is `min(MAX_MESSAGE_BOX_WIDTH, availableWidth)`.

### Parameters
None.

### Returns
`int`  -  box width in scaled pixels, never below 40.

---

## wrapMessages

### Signature
```java
private static List<RenderedMessage> wrapMessages(int boxWidth)
```

### Description
Wraps every queued message to the text width. The line width is `max(20, boxWidth - BOX_PADDING * 2)`, so narrow windows still leave room for at least a few characters; each `CenteredMessage` translates its key and produces a `RenderedMessage`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `boxWidth` | `int` | Outer box width as returned by `messageBoxWidth`. |

### Returns
`List<RenderedMessage>`  -  one rendered message per queue entry, in queue order.

---

## renderedMessagesHeight

### Signature
```java
private static int renderedMessagesHeight(List<RenderedMessage> renderedMessages)
```

### Description
Sums `height()` over the wrapped messages to obtain the text block height; the caller adds `BOX_PADDING * 2` to get the box height.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `renderedMessages` | `List<RenderedMessage>` | Wrapped messages produced by `wrapMessages`. |

### Returns
`int`  -  total text height in scaled pixels (`0` for an empty list).

---

## CenteredMessage

### Signature
```java
private record CenteredMessage(MessageType type, long displayTimeMs, long createdAtMs, String translationKey, Object[] args)
```

### Description
Private record describing one queued HUD message: the severity, its lifetime, the creation timestamp, the translation key, and a cloned argument array. The canonical constructor performs no validation; `show` is responsible for enqueuing timestamped instances.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `type` | `MessageType` | Severity whose formatting is prefixed to each rendered line. |
| `displayTimeMs` | `long` | Lifetime in milliseconds, always `MESSAGE_LIFETIME_MS` when created by `show`. |
| `createdAtMs` | `long` | `System.currentTimeMillis()` at enqueue time; the expiry baseline. |
| `translationKey` | `String` | Key (or literal text) translated lazily during `wrap`. |
| `args` | `Object[]` | Cloned format arguments passed to `StringUtils.translate`. |

### Returns
`CenteredMessage` instance.

---

## hasExpired

### Signature
```java
private boolean hasExpired(long currentTimeMs)
```

### Description
Returns `currentTimeMs > createdAtMs + displayTimeMs`, so an entry is pruned strictly after its lifetime has passed; equality with the deadline still renders. Purely arithmetic, no side effects.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `currentTimeMs` | `long` | Wall-clock timestamp captured once per render pass. |

### Returns
`boolean`  -  `true` when the message should be dropped.

---

## wrap

### Signature
```java
private RenderedMessage wrap(int maxLineWidth)
```

### Description
Translates `translationKey` with `args` through `StringUtils.translate`, splits the result into display lines with `StringUtils.splitTextToLines(lines, text, maxLineWidth)`, and wraps them into a `RenderedMessage` carrying the same `type`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `maxLineWidth` | `int` | Maximum line width in scaled pixels, at least 20 when called from `wrapMessages`. |

### Returns
`RenderedMessage`  -  the message split into one or more display lines.

---

## RenderedMessage

### Signature
```java
private record RenderedMessage(MessageType type, List<String> lines)
```

### Description
Private record holding an already-translated and wrapped message. `lines` is not defensively copied; the list is created fresh by `CenteredMessage.wrap` and read-only afterwards apart from iteration.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `type` | `MessageType` | Severity supplying the formatting code via `getFormatting()`. |
| `lines` | `List<String>` | Display lines produced by `StringUtils.splitTextToLines`. |

### Returns
`RenderedMessage` instance.

---

## height

### Signature
```java
private int height()
```

### Description
Computes `lines.size() * (StringUtils.getFontHeight() + 1) - 1 + MESSAGE_HEIGHT_EXTRA`: one font line plus a one-pixel separator per line, minus the separator that would follow the last line, plus the fixed breathing room.

### Parameters
None.

### Returns
`int`  -  block height in scaled pixels.

---

## renderAt

### Signature
```java
private int renderAt(GuiContext ctx, int x, int y)
```

### Description
Draws every line at `x`, starting at `y` and advancing by `StringUtils.getFontHeight() + 1`. Each line is prefixed with `this.type.getFormatting()` and suffixed with `GuiBase.TXT_RST` at colour `0xFFFFFFFF`, so colour codes from the translation cannot leak past the message. It returns the Y position after the last line plus `MESSAGE_GAP`, which the caller feeds into the next message.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `ctx` | `GuiContext` | Render context used for `StringUtils.drawString`. |
| `x` | `int` | Scaled left edge, already inset by `BOX_PADDING`. |
| `y` | `int` | Scaled top edge of this message's first line. |

### Returns
`int`  -  Y coordinate where the next message should start.

---

## See Also

- **Software Detailed Design:** [LvcGuiMessages_SDD.md](./LvcGuiMessages_SDD.md)
- **Related:** [`LvcFriendlyErrors`](../LvcFriendlyErrors.md), [`LvcUserActionException`](../LvcUserActionException.md), [`LvcDiagnostics`](../LvcDiagnostics.md)

# LvcFriendlyErrors

> **Software Detailed Documentation:** [LvcFriendlyErrors_SDD.md](./LvcFriendlyErrors_SDD.md)  
> **Source File:** [LvcFriendlyErrors.java](../../../../../../../src/main/java/me/arnavpmr/lvc/LvcFriendlyErrors.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [LvcFriendlyErrors (Constructor)](#lvcfriendlyerrors-constructor)
- [message (Operation, Exception)](#message-operation-exception)
- [message (Operation, Exception, boolean)](#message-operation-exception-boolean)
- [findReason](#findreason)
- [Operation (Enum)](#operation-enum)
- [displayName](#displayname)
- [FriendlyMessage (Record)](#friendlymessage-record)
- [args](#args)
- [See Also](#see-also)


## Usage

`LvcFriendlyErrors` maps an exception thrown by an LVC task to a translatable, user-facing message. [`LvcGuiMessages`](./gui/LvcGuiMessages.md) calls `message` from `showTaskError` and builds a synthetic exception for its `showUnloadedTrackedChunks` preflight, then renders the returned translation key with its arguments instead of showing raw exception text. A caller passes the `Operation` it was performing and the caught `Exception`; the exception's cause chain is searched for an [`LvcUserActionException`](./LvcUserActionException.md), whose `Reason` selects the message. Errors with no such marker fall back to the generic "unexpected" key, so callers never need a mapping table of their own. The class is static-only and is never instantiated.

---

## Decomposition Diagram

Function-level call decomposition for `LvcFriendlyErrors.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/LvcFriendlyErrors.java
skinparam packageStyle rectangle

rectangle "LvcFriendlyErrors.java" <<FileLevel>> as file_LvcFriendlyErrors {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcFriendlyErrors {
    component "LvcFriendlyErrors.java::<b>FriendlyMessage()</b>" <<FunctionLevel>> as m_1
    component "LvcFriendlyErrors.java::<b>LvcFriendlyErrors()</b>" <<FunctionLevel>> as m_2
    component "LvcFriendlyErrors.java::<b>args()</b>" <<FunctionLevel>> as m_3
    component "LvcFriendlyErrors.java::<b>displayName()</b>" <<FunctionLevel>> as m_4
    component "LvcFriendlyErrors.java::<b>findReason()</b>" <<FunctionLevel>> as m_5
    component "LvcFriendlyErrors.java::<b>message()</b>" <<FunctionLevel>> as m_6
  }
}

cloud "reason()" as ext_1

m_1 <--> m_3
m_5 --> ext_1
m_6 <--> m_5
m_6 <--> m_1
m_6 <--> m_4
@enduml
```

PlantUML sources: [light theme](LvcFriendlyErrors_decomposition_light.puml) · [dark theme](LvcFriendlyErrors_decomposition_dark.puml)

---

## Fields

- `KEY_CHUNKS_UNLOADED` (`String`)  -  Translation key `"gitmatica.error.lvc_project.friendly_chunks_unloaded"`; formatted with the operation display name.
- `KEY_CHUNKS_INTERRUPTED` (`String`)  -  Translation key `"gitmatica.error.lvc_project.friendly_chunks_interrupted"` used for chunk failures during recovery; formatted with the operation display name.
- `KEY_OUT_OF_WORLD_BOUNDS` (`String`)  -  Translation key `"gitmatica.error.lvc_project.friendly_out_of_world_bounds"`; no format arguments.
- `KEY_WRONG_DIMENSION` (`String`)  -  Translation key `"gitmatica.error.lvc_project.friendly_wrong_dimension"`; no format arguments.
- `KEY_NO_AUTHORITATIVE_WORLD` (`String`)  -  Translation key `"gitmatica.error.lvc_project.friendly_no_authoritative_world"`; no format arguments.
- `KEY_MISSING_PLACEMENT` (`String`)  -  Translation key `"gitmatica.error.lvc_project.friendly_missing_placement"`; no format arguments.
- `KEY_MISSING_HEAD` (`String`)  -  Translation key `"gitmatica.error.lvc_project.friendly_missing_head"`; no format arguments.
- `KEY_UNEXPECTED` (`String`)  -  Translation key `"gitmatica.error.lvc_project.friendly_unexpected"` used when no reason is found; formatted with the operation display name.

---

## LvcFriendlyErrors (Constructor)

### Signature
```java
private LvcFriendlyErrors()
```

### Description
Private no-op constructor that keeps this static mapping helper from being instantiated.

### Parameters
None.

### Returns
`LvcFriendlyErrors` instance.

---

## message (Operation, Exception)

### Signature
```java
public static FriendlyMessage message(Operation operation, Exception error)
```

### Description
Convenience overload that delegates to `message(operation, error, false)`, so chunk failures use the "unloaded" wording rather than the recovery-oriented "interrupted" wording.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `operation` | `Operation` | Operation that failed; its display name becomes the message argument. Must be non-null. |
| `error` | `Exception` | Caught exception whose cause chain is searched for a `LvcUserActionException`. Must be non-null. |

### Returns
`FriendlyMessage`  -  the mapped message, with the same fields the three-argument overload produces.

---

## message (Operation, Exception, boolean)

### Signature
```java
public static FriendlyMessage message(Operation operation, Exception error, boolean mayNeedRecovery)
```

### Description
Both arguments are null-checked with `Objects.requireNonNull` before any mapping happens. `findReason` supplies the `LvcUserActionException.Reason`, or `null` when the chain carries none; a `null` reason produces `KEY_UNEXPECTED` with `operation.displayName()` as its only argument, a `null` reason field, and `expected == false`. Otherwise the switch over `Reason` selects one key: `TRACKED_CHUNK_UNLOADED` and `TRACKED_CHUNK_UNREADABLE` both use `KEY_CHUNKS_INTERRUPTED` when `mayNeedRecovery` is true and `KEY_CHUNKS_UNLOADED` otherwise, passing the operation display name, while the other five reasons use their dedicated key with an empty argument array. Every mapped message preserves the matched reason and sets `expected == true`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `operation` | `Operation` | Operation that failed; its `displayName()` is substituted for the `%s` placeholder of the chunk and unexpected keys. Must be non-null. |
| `error` | `Exception` | Caught exception whose cause chain is searched. Must be non-null. |
| `mayNeedRecovery` | `boolean` | When true, chunk failures report the recovery-oriented `KEY_CHUNKS_INTERRUPTED` text instead of `KEY_CHUNKS_UNLOADED`; has no effect on any other reason. |

### Returns
`FriendlyMessage`  -  translation key, format arguments, matched `Reason` (or `null`), and the `expected` flag.

---

## findReason

### Signature
```java
@Nullable
public static LvcUserActionException.Reason findReason(Throwable throwable)
```

### Description
Walks `throwable` and each `getCause()` link until it finds a `LvcUserActionException`, returning that exception's `reason()`. A `HashSet` of visited throwables ends the walk if a cause chain loops back, and a `null` input returns `null` immediately. Only the cause chain is inspected; suppressed exceptions and message text are ignored.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `throwable` | `Throwable` | Exception (or wrapper) to inspect; may be `null`, which yields `null`. |

### Returns
`LvcUserActionException.Reason`  -  the first reason found on the chain, or `null` when the chain contains no `LvcUserActionException`.

---

## Operation (Enum)

### Signature
```java
public enum Operation
```

### Description
Nested enum of the user-facing operations whose failures are reported through friendly messages. Each constant stores the display name returned by `displayName()`, and that name is the argument substituted into the chunk and unexpected message texts. GUI call sites import the nested type directly (`import me.arnavpmr.lvc.LvcFriendlyErrors.Operation;`) so they can pass a constant without further qualification.

| Constant | Display name |
|----------|--------------|
| `MERGE_BRANCH` | `"Merge Branch"` |
| `RECOVERY` | `"Recovery"` |
| `CLEAR_AREA` | `"Clear Area"` |
| `DISCARD_CHANGES` | `"Discard Changes"` |
| `SAVE_VERSION` | `"Save Version"` |
| `UPDATE_AREAS` | `"Update Areas"` |
| `START_VERIFICATION` | `"Start Verification"` |
| `CHECKOUT` | `"Checkout"` |
| `CHECKOUT_BRANCH` | `"Checkout Branch"` |
| `DELETE_VERSION` | `"Delete Version"` |
| `LOAD_OVERLAY` | `"Load Overlay"` |
| `PROJECT_BROWSER` | `"Project Browser"` |

### Parameters
None.

### Returns
`Operation`  -  the enum type; each constant carries one display name.

---

## displayName

### Signature
```java
public String displayName()
```

### Description
Returns the display name supplied to the constant's constructor, for example `"Save Version"`. It is used verbatim in the `%s` slot of the chunk and unexpected messages and in the message of the synthetic preflight exception built by `LvcGuiMessages.showUnloadedTrackedChunks`.

### Parameters
None.

### Returns
`String`  -  the constant's display name; never null.

---

## FriendlyMessage (Record)

### Signature
```java
public record FriendlyMessage(String translationKey, Object[] args, @Nullable LvcUserActionException.Reason reason,
                              boolean expected)
```

### Description
Nested record describing one prepared message: the translation key to resolve, the ordered format arguments, the reason that produced it (`null` for unexpected errors), and whether the condition is expected. The compact constructor requires `translationKey` non-null and replaces `args` with a clone; `args()` clones again on every call, so neither the creator nor a caller can mutate the stored array through the reference it holds. A `null` `args` is not checked explicitly and fails with `NullPointerException` when the clone is attempted.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `translationKey` | `String` | Key to resolve, e.g. `"gitmatica.error.lvc_project.friendly_missing_head"`; non-null. |
| `args` | `Object[]` | Format arguments for the translated text, in placeholder order; non-null and defensively copied. |
| `reason` | `LvcUserActionException.Reason` | Reason that produced the message, or `null` when none was found. |
| `expected` | `boolean` | `true` for a recognized user-action condition, `false` for an unclassified failure. |

### Returns
`FriendlyMessage` record instance.

---

## args

### Signature
```java
public Object[] args()
```

### Description
Overridden record accessor that returns a fresh copy of the stored argument array, so callers can render the message without gaining write access to its state. Each call allocates a new array.

### Parameters
None.

### Returns
`Object[]`  -  defensive copy of the message's format arguments.

---

## See Also

- **Software Detailed Design:** [LvcFriendlyErrors_SDD.md](./LvcFriendlyErrors_SDD.md)

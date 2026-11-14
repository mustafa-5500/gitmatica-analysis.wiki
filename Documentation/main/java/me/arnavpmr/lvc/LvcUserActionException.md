# LvcUserActionException

> **Software Detailed Documentation:** [LvcUserActionException_SDD.md](./LvcUserActionException_SDD.md)  
> **Source File:** [LvcUserActionException.java](../../../../../../../src/main/java/me/arnavpmr/lvc/LvcUserActionException.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [LvcUserActionException (Constructor)](#lvcuseractionexception-constructor)
- [LvcUserActionException (Constructor, Throwable)](#lvcuseractionexception-constructor-throwable)
- [reason](#reason)
- [Reason (Enum)](#reason-enum)
- [See Also](#see-also)


## Usage

`LvcUserActionException` is thrown when an LVC operation fails for a condition the player can act on, such as unloaded tracked chunks, a project placed in another dimension, or a missing HEAD. Throw sites in the world-access, capture, overlay, semantic, and branch-merge layers construct it with a `Reason` and a developer-readable message, and it propagates through the existing `throws IOException` signatures of the task and repository layers because it is an `IOException`. Task error handling passes it to [`LvcFriendlyErrors`](./LvcFriendlyErrors.md), which walks the cause chain and maps `reason()` to translated text, while some synchronous GUI paths insert `getMessage()` into a translated failure string, so the message can also surface in the UI verbatim. The reason is mandatory and fixed at construction, so the failure category cannot change after the object is thrown.

---

## Decomposition Diagram

Function-level call decomposition for `LvcUserActionException.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/LvcUserActionException.java
skinparam packageStyle rectangle

rectangle "LvcUserActionException.java" <<FileLevel>> as file_LvcUserActionException {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcUserActionException {
    component "LvcUserActionException.java::<b>LvcUserActionException()</b>" <<FunctionLevel>> as m_1
    component "LvcUserActionException.java::<b>reason()</b>" <<FunctionLevel>> as m_2
  }
}

@enduml
```

PlantUML sources: [light theme](LvcUserActionException_decomposition_light.puml) · [dark theme](LvcUserActionException_decomposition_dark.puml)

---

## Fields

- `reason` (`Reason`)  -  Machine-readable failure category; assigned once from the constructor's non-null argument and never mutated.

---

## LvcUserActionException (Constructor)

### Signature
```java
public LvcUserActionException(Reason reason, String message)
```

### Description
Passes `message` to `super(message)` and stores the reason after a `Objects.requireNonNull(reason, "reason")` guard, so a null reason fails with a `NullPointerException` whose message is `reason`. The text may be null, since `IOException` accepts a null message; it is intended for logs rather than for the player.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `reason` | `Reason` | Failure category used by the GUI mapping; non-null. |
| `message` | `String` | Developer-facing explanation, typically naming the position, world, or project that caused the failure. |

### Returns
`LvcUserActionException` instance.

---

## LvcUserActionException (Constructor, Throwable)

### Signature
```java
public LvcUserActionException(Reason reason, String message, Throwable cause)
```

### Description
Passes both `message` and `cause` to `super(message, cause)` so the original failure is preserved for the stack trace, then applies the same non-null guard to the reason. The overload exists for throw sites where a lower-level `IOException` or JGit failure explains the condition and would otherwise be lost from the stack trace.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `reason` | `Reason` | Failure category used by the GUI mapping; non-null. |
| `message` | `String` | Developer-facing explanation of the condition. |
| `cause` | `Throwable` | Underlying failure exposed through `getCause()`. |

### Returns
`LvcUserActionException` instance.

---

## reason

### Signature
```java
public Reason reason()
```

### Description
Returns the reason passed to the constructor. The value is final, so repeated calls always return the same constant; `LvcFriendlyErrors.findReason` stops at the first exception of this type on a cause chain and reads this accessor.

### Parameters
None.

### Returns
`Reason`  -  the failure category; never null.

---

## Reason (Enum)

### Signature
```java
public enum Reason
```

### Description
Nested enum listing the closed set of user-action conditions Gitmatica recognizes. It declares no constructor and no methods, so each constant is a plain marker; [`LvcFriendlyErrors`](./LvcFriendlyErrors.md) switches over the constants to choose a translation key and must be updated when a constant is added.

| Constant | Meaning |
|----------|---------|
| `TRACKED_CHUNK_UNLOADED` | A chunk that the operation must read or write is not currently loaded. |
| `TRACKED_CHUNK_UNREADABLE` | The world reader cannot produce an authoritative block state for a tracked position. |
| `OUT_OF_WORLD_BOUNDS` | A restore or capture target lies outside the world's build height. |
| `WRONG_DIMENSION` | The project's placement belongs to a different dimension than the operation's world. |
| `NO_AUTHORITATIVE_WORLD` | The operation needs singleplayer or integrated-server authority that is not available. |
| `MISSING_PLACEMENT` | The project's Gitmatica placement is not loaded, so its area is unknown. |
| `MISSING_HEAD` | The project has no HEAD commit or version to read from or compare against. |

### Parameters
None.

### Returns
`Reason`  -  the enum type; one constant per recognized condition.

---

## See Also

- **Software Detailed Design:** [LvcUserActionException_SDD.md](./LvcUserActionException_SDD.md)

# LvcFriendlyErrors — Software Detailed Design

> **API Documentation:** [LvcFriendlyErrors.md](./LvcFriendlyErrors.md)  
> **Source File:** [LvcFriendlyErrors.java](../../../../../../../src/main/java/me/arnavpmr/lvc/LvcFriendlyErrors.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `message()` (Exception)](#6-message-exception)
- [7. `message()` (boolean)](#7-message-boolean)
- [8. `findReason()`](#8-findreason)
- [9. `Operation()`](#9-operation)
- [10. `displayName()`](#10-displayname)
- [11. `FriendlyMessage()`](#11-friendlymessage)
- [12. `args()`](#12-args)


## Usage

This class sits between task/workflow code that throws and the GUI that reports failures. [`LvcGuiMessages`](./gui/LvcGuiMessages.md) calls `LvcFriendlyErrors.message` from its `showTaskError` path, which runs on the client thread when an operation reports a failure, and its preflight helper wraps its own `LvcUserActionException` before calling the same mapping. The class owns no state and has no lifecycle: every call is a pure function of the operation, the exception's cause chain, and the recovery flag.

---

## 1. Overview

`LvcFriendlyErrors` converts the internal, developer-facing vocabulary of [`LvcUserActionException.Reason`](./LvcUserActionException.md) into translation keys, translation arguments, and an `expected` flag that tells the GUI whether a failure is a recognized user condition or a genuine bug. The seven reasons describe actionable world/project states (unloaded tracked chunks, a wrong dimension, a missing placement or HEAD, and so on); everything else collapses into one "unexpected" message that points the player at the log.

The mapping and the message shape are deliberately separate. `FriendlyMessage` is an immutable carrier whose argument array is cloned on construction and on every `args()` call, so translation code can never corrupt a message that is also logged. The reason is preserved on the result (or is `null` for unexpected errors) so `LvcGuiMessages.showTaskError` can log a structured line containing the operation, the reason, the key, and the raw exception summary while the player only sees the translated text.

The eight key constants must match entries in the mod's language files, which live under `assets/gitmatica/lang/`; the chunk and unexpected texts contain a single `%s` placeholder for the operation display name, while the other five texts contain none. Changing a mapping therefore requires a matching lang-file entry in every shipped locale.

Nested types:

- `Operation`  -  the fixed set of user-visible operations that can fail; each constant carries its display name (`MERGE_BRANCH`, `RECOVERY`, `CLEAR_AREA`, `DISCARD_CHANGES`, `SAVE_VERSION`, `UPDATE_AREAS`, `START_VERIFICATION`, `CHECKOUT`, `CHECKOUT_BRANCH`, `DELETE_VERSION`, `LOAD_OVERLAY`, `PROJECT_BROWSER`).
- `FriendlyMessage`  -  immutable result record holding the translation key, format arguments, matched reason, and `expected` flag.

---

## Decomposition Diagram

Function-level call decomposition for `LvcFriendlyErrors.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc;
```

```java
import java.util.HashSet;
import java.util.Objects;
import java.util.Set;
import javax.annotation.Nullable;
```

- `java.util` (`HashSet`, `Set`)  -  cycle guard while walking the cause chain in `findReason`.
- `java.util.Objects`  -  `requireNonNull` guards for the `message` parameters and the `FriendlyMessage.translationKey` component.
- `javax.annotation.Nullable`  -  marks the nullable `findReason` result and the nullable `reason` component.

The class depends only on the JDK plus its own nested types, so it can be called from any layer without pulling in GUI or storage classes.

---

## 3. Class Declaration

```java
public final class LvcFriendlyErrors
{
```

`final` with a single private constructor: a non-extendable, non-instantiable namespace holding constants and static mapping functions.

---

## 4. Instance Fields

```java
private static final String KEY_CHUNKS_UNLOADED;
private static final String KEY_CHUNKS_INTERRUPTED;
private static final String KEY_OUT_OF_WORLD_BOUNDS;
private static final String KEY_WRONG_DIMENSION;
private static final String KEY_NO_AUTHORITATIVE_WORLD;
private static final String KEY_MISSING_PLACEMENT;
private static final String KEY_MISSING_HEAD;
private static final String KEY_UNEXPECTED;
```

| Field | Type | Description |
|-------|------|-------------|
| `KEY_CHUNKS_UNLOADED` | `String` | `"gitmatica.error.lvc_project.friendly_chunks_unloaded"`; chunk failure outside recovery, takes the operation display name. |
| `KEY_CHUNKS_INTERRUPTED` | `String` | `"gitmatica.error.lvc_project.friendly_chunks_interrupted"`; chunk failure while `mayNeedRecovery` is set, takes the operation display name. |
| `KEY_OUT_OF_WORLD_BOUNDS` | `String` | `"gitmatica.error.lvc_project.friendly_out_of_world_bounds"`; no placeholders. |
| `KEY_WRONG_DIMENSION` | `String` | `"gitmatica.error.lvc_project.friendly_wrong_dimension"`; no placeholders. |
| `KEY_NO_AUTHORITATIVE_WORLD` | `String` | `"gitmatica.error.lvc_project.friendly_no_authoritative_world"`; no placeholders. |
| `KEY_MISSING_PLACEMENT` | `String` | `"gitmatica.error.lvc_project.friendly_missing_placement"`; no placeholders. |
| `KEY_MISSING_HEAD` | `String` | `"gitmatica.error.lvc_project.friendly_missing_head"`; no placeholders. |
| `KEY_UNEXPECTED` | `String` | `"gitmatica.error.lvc_project.friendly_unexpected"`; fallback for unclassified errors, takes the operation display name. |

---

## 5. Constructor

```java
private LvcFriendlyErrors()
```

Empty and private. It exists only to suppress the implicit public constructor of the static utility class; no field initialization happens beyond the constant assignments.

---

## 6. `message()` (Exception)

```java
public static FriendlyMessage message(Operation operation, Exception error)
```

Delegates to the three-argument overload with `mayNeedRecovery == false`, so the same exception answered through this entry point always yields the "unloaded" chunk wording rather than the "interrupted" wording. No validation or cause-chain work happens in this method itself; both are performed by the callee.

---

## 7. `message()` (boolean)

```java
public static FriendlyMessage message(Operation operation, Exception error, boolean mayNeedRecovery)
```

The method performs the whole mapping:

1. `Objects.requireNonNull` rejects a null `operation` or `error` with a `NullPointerException` naming the argument; a null error is therefore a programming error, not an "unexpected" message.
2. `findReason(error)` walks the cause chain once.
3. If no reason was found, it returns `new FriendlyMessage(KEY_UNEXPECTED, new Object[] { operation.displayName() }, null, false)`. The null reason is what lets the caller log that nothing was classified.
4. Otherwise a `switch` expression over the closed `Reason` enum selects the key. `TRACKED_CHUNK_UNLOADED` and `TRACKED_CHUNK_UNREADABLE` share a branch and choose `KEY_CHUNKS_INTERRUPTED` when `mayNeedRecovery` is true, `KEY_CHUNKS_UNLOADED` when false; both pass `operation.displayName()`. The remaining five reasons each map to a dedicated key with `new Object[0]`.
5. Every reason-driven branch passes `expected == true` and keeps the matched `reason`, which is what distinguishes a handled user condition from the fallback path.

The switch has no `default` branch, so adding a `Reason` constant forces a compile error here instead of silently falling back to "unexpected". The returned argument arrays are fresh per call and are cloned again by the `FriendlyMessage` compact constructor.

---

## 8. `findReason()`

```java
@Nullable
public static LvcUserActionException.Reason findReason(Throwable throwable)
```

Implements a small linear walk over the cause chain. It keeps a `HashSet<Throwable> seen`, starts at `throwable`, and loops while the current node is non-null and was successfully added to the set; the `seen.add` check is what prevents an infinite loop if a throwable's cause chain is cyclic. On each node it tests `instanceof LvcUserActionException` and returns `reason()` for the first match. If the chain ends, or the same throwable is reached twice, the method returns `null`.

The walk is intentionally shallow: suppressed exceptions are not visited, and a reason buried in a wrapper that overrides `getCause()` with an unrelated throwable is only found if the override still exposes the chain. A null argument returns null without touching the set.

---

## 9. `Operation()`

```java
public enum Operation
```

Declares the nested enum and its single constructor, `Operation(String displayName)`, which stores the argument in the private final `displayName` field. The twelve constants spell out the operations for which the GUI can show a friendly failure, and their names are the human-readable labels used in translated text (for example `SAVE_VERSION`  -  `"Save Version"`). Because the enum is nested, call sites import `me.arnavpmr.lvc.LvcFriendlyErrors.Operation` and pass constants such as `Operation.CHECKOUT` to `LvcGuiMessages.showTaskError`; the enum lives here so that the key mapping and the operation vocabulary cannot drift apart.

---

## 10. `displayName()`

```java
public String displayName()
```

Returns the `displayName` field that the constant was constructed with. The value is never null because every constant passes a literal, and `message` relies on that when it puts the name into the argument array. No localization happens here: the display name is an English label used inside the translated sentence and in log output.

---

## 11. `FriendlyMessage()`

```java
public record FriendlyMessage(String translationKey, Object[] args, @Nullable LvcUserActionException.Reason reason,
                              boolean expected)
```

Public nested record that is the sole result type of the mapping. The compact constructor calls `Objects.requireNonNull(translationKey, "translationKey")` and then `args = args.clone()`; cloning at construction means a caller that builds the array inline cannot change the message afterwards. `reason` is explicitly allowed to be null, and `expected` carries the classification decided by `message`.

The three remaining accessors are implicit. The record does not verify that the key exists in a language file, does not translate anything, and does not keep the operation that produced it; the GUI decides how to render it and logs the surrounding context itself.

---

## 12. `args()`

```java
public Object[] args()
```

Overrides the implicit accessor to return `this.args.clone()` on every call. The clone is what makes the record safe to store and pass around: a renderer that sorts or rewrites the array cannot affect a later log line built from the same message. The cost is one small array allocation per call, which is irrelevant at the rate errors are reported.

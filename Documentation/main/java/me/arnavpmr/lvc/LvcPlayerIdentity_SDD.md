# LvcPlayerIdentity — Software Detailed Design

> **API Documentation:** [LvcPlayerIdentity.md](./LvcPlayerIdentity.md)  
> **Source File:** [LvcPlayerIdentity.java](../../../../../../../src/main/java/me/arnavpmr/lvc/LvcPlayerIdentity.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `email()`](#6-email)
- [7. `toPersonIdent()`](#7-topersonident)


## Usage

GUI workflows build an identity from the local player when they start an operation that will create a commit, and the resulting record is carried through the task and repository layers as a plain parameter. Commit helpers convert it once, at the point where JGit needs an author -- for example `LvcRepository.createCommit` calls `player.toPersonIdent()` before constructing the commit -- while capture, publish, and merge flows pass the same instance down to the storage calls that write objects and refs. Creation happens on the client thread; the record is immutable, so it can be handed to the asynchronous task that performs Git work without copying or synchronization.

---

## 1. Overview

The class isolates the one place where Gitmatica turns a Minecraft account into Git metadata. LVC commits need an author name and an email, and Minecraft exposes a display name plus a UUID; the record stores exactly those two values and derives the email as `<uuid>@minecraft`. Deriving rather than storing the address keeps the two representations consistent, and the UUID makes the identity stable even if the display name changes.

The constructor is the only validation point. It runs before any field assignment, so a blank name cannot produce a partially constructed record, and it uses `IllegalArgumentException` for a missing name but `Objects.requireNonNull` for the UUID; call sites pass `player.getUUID()` and `player.getName().getString()` directly and rely on those two guarantees. The name is used verbatim as the Git author name -- there is no trimming, whitespace collapsing, or filtering of characters that Git might treat specially.

`toPersonIdent` deliberately leaves the timestamp to JGit. Commit code calls it when the commit is created, so the author time reflects the commit rather than the moment the GUI collected the identity, and repeated calls for the same record produce different times but identical name and email.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcPlayerIdentity.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/LvcPlayerIdentity.java
skinparam packageStyle rectangle

rectangle "LvcPlayerIdentity.java" <<FileLevel>> as file_LvcPlayerIdentity {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcPlayerIdentity {
    component "LvcPlayerIdentity.java::<b>LvcPlayerIdentity()</b>" <<FunctionLevel>> as m_1
    component "LvcPlayerIdentity.java::<b>email()</b>" <<FunctionLevel>> as m_2
    component "LvcPlayerIdentity.java::<b>toPersonIdent()</b>" <<FunctionLevel>> as m_3
  }
}

m_3 <--> m_2
@enduml
```

PlantUML sources: [light theme](LvcPlayerIdentity_decomposition_light.puml) · [dark theme](LvcPlayerIdentity_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc;
```

```java
import java.util.Objects;
import java.util.UUID;
import org.eclipse.jgit.lib.PersonIdent;
```

- `java.util.Objects`  -  `requireNonNull` guard for the UUID component.
- `java.util.UUID`  -  the player identifier component, also the source of the derived email.
- `org.eclipse.jgit.lib.PersonIdent`  -  the JGit author/committer value produced by `toPersonIdent`.

---

## 3. Class Declaration

```java
public record LvcPlayerIdentity(String name, UUID uuid) {
```

A public record, so it is implicitly final and gets private final fields, canonical accessors, and value-based `equals`, `hashCode`, and `toString`. It declares its canonical constructor explicitly, which is why the validation can live with the fields instead of in a separate factory. The opening brace on the header line is the only style difference from the other classes in this package.

---

## 4. Instance Fields

```java
private final String name;
private final UUID uuid;
```

| Field | Type | Description |
|-------|------|-------------|
| `name` | `String` | Git author name captured from the player; assigned unchanged after the blank check, never mutated. |
| `uuid` | `UUID` | Player account UUID; non-null, used by `email()`, never mutated. |

---

## 5. Constructor

```java
public LvcPlayerIdentity(String name, UUID uuid)
```

The explicit canonical constructor validates before assigning anything: `name == null || name.isBlank()` throws `IllegalArgumentException("Player name must not be blank")`, then `this.name` is assigned, and finally `this.uuid = Objects.requireNonNull(uuid, "uuid")`. The order matters because the UUID guard is inside the assignment expression, so a null UUID never leaves a record published with a default field. No normalization is applied to the name, and no email is computed or cached here.

---

## 6. `email()`

```java
public String email()
```

Returns `this.uuid + "@minecraft"`, relying on `UUID.toString()` to produce the canonical hyphenated form. Deriving the value on each call means there is no second field to keep in sync, and the result is deterministic for a given UUID. The domain is a fixed literal, not a configurable address, so Git history from an LVC repository always shows the same synthetic address scheme.

---

## 7. `toPersonIdent()`

```java
public PersonIdent toPersonIdent()
```

Constructs `new PersonIdent(this.name, this.email())`. That JGit constructor uses the current time and the default time zone, so the author timestamp is the moment of the call rather than the moment the identity was captured; callers invoke it while creating the commit. Nothing about the record is mutated, and a later call produces a new `PersonIdent` with the same name and email.

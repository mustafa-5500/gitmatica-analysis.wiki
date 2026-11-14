# LvcPlayerIdentity

> **Software Detailed Documentation:** [LvcPlayerIdentity_SDD.md](./LvcPlayerIdentity_SDD.md)  
> **Source File:** [LvcPlayerIdentity.java](../../../../../../../src/main/java/me/arnavpmr/lvc/LvcPlayerIdentity.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [LvcPlayerIdentity (Constructor)](#lvcplayeridentity-constructor)
- [email](#email)
- [toPersonIdent](#topersonident)
- [See Also](#see-also)


## Usage

`LvcPlayerIdentity` records who is authoring a Git operation in an LVC repository. GUI workflows construct it on the client thread from the local player -- `new LvcPlayerIdentity(player.getName().getString(), player.getUUID())` -- and pass it to the repository and semantic helpers that create commits, where `toPersonIdent()` supplies the JGit author. The constructor rejects a blank name and a null UUID, so downstream Git code can assume a usable author. The record is immutable and can safely cross into the asynchronous task that performs the commit.

---

## Decomposition Diagram

Function-level call decomposition for `LvcPlayerIdentity.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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

## Fields

- `name` (`String`)  -  Player display name used verbatim as the Git author name; non-null and non-blank after construction, and not trimmed or otherwise normalized.
- `uuid` (`UUID`)  -  Minecraft account UUID used to derive the author email; non-null.

---

## LvcPlayerIdentity (Constructor)

### Signature
```java
public LvcPlayerIdentity(String name, UUID uuid)
```

### Description
Explicit canonical constructor. It rejects a `null` or blank `name` with `IllegalArgumentException("Player name must not be blank")` before any field is assigned, then stores the name unchanged and stores `uuid` after `Objects.requireNonNull(uuid, "uuid")`. A null name therefore produces the `IllegalArgumentException`, not a `NullPointerException`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `name` | `String` | Player name to record as the Git author; must be non-null and contain at least one non-whitespace character. |
| `uuid` | `UUID` | Player UUID used for the derived email; non-null. |

### Returns
`LvcPlayerIdentity` instance.

---

## email

### Signature
```java
public String email()
```

### Description
Builds the Git author email as `uuid + "@minecraft"`, for example `069a79f4-44e9-4726-a5be-fca90e38aaf5@minecraft`. The address is derived on every call rather than stored, so it cannot drift from the UUID.

### Parameters
None.

### Returns
`String`  -  `<uuid>@minecraft`.

---

## toPersonIdent

### Signature
```java
public PersonIdent toPersonIdent()
```

### Description
Creates a JGit `PersonIdent` with this identity's name and `email()`. No timestamp or time zone is supplied, so JGit uses the current time and the JVM default time zone; each call therefore produces a fresh commit-time identity.

### Parameters
None.

### Returns
`PersonIdent`  -  author/committer identity for a new commit.

---

## See Also

- **Software Detailed Design:** [LvcPlayerIdentity_SDD.md](./LvcPlayerIdentity_SDD.md)

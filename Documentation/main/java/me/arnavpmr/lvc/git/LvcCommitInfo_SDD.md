# LvcCommitInfo — Software Detailed Design

> **API Documentation:** [LvcCommitInfo.md](./LvcCommitInfo.md)  
> **Source File:** [LvcCommitInfo.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/git/LvcCommitInfo.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)


## Usage

Instances are created only inside [`LvcGitHistoryOps`](./LvcGitHistoryOps.md) `listCommits`, which walks the focused branch history newest-first with JGit and copies the interesting parts of each `RevCommit` into this record before closing the repository. The list is returned to the project controller and refreshed into the history widget, where entries are located by their `id()` string rather than by object identity. Because every component is a `String` or an `int`, the record can safely outlive the `Git`/`RevWalk` handles that produced it and can be cached until the next refresh.

---

## 1. Overview

`LvcCommitInfo` is a view model rather than a domain object: it flattens a `RevCommit` plus one manifest lookup into exactly the fields the history UI needs, so widgets never touch JGit. The type also centralizes the display conventions — eight-character abbreviation, author-only identity, preformatted local time — which keeps the list and the metadata panel consistent with each other.

The producer determines most of the values. `id` is the full hash and `shortId` its first eight characters; `message` and `description` split `RevCommit.getFullMessage()` so the metadata panel can show a title and a body without re-parsing the message; `time` is formatted through `LvcGitHistoryOps.formatCommitTime` using `yyyy-MM-dd HH:mm:ss` in the JVM default zone; and `subRegionCount` comes from reading the manifest blob at that commit, with `-1` as the "unknown" sentinel when the blob is absent or unparseable. `changes` is a reserved slot that `listCommits` always fills with the empty string, so the metadata panel falls back to the translated `gitmatica.gui.label.lvc_project.changes_unavailable` text. The record itself enforces nothing: the implicit canonical constructor stores the components as given, `description` and `changes` may be null for callers that build one themselves, and the GUI null-checks both before rendering.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcCommitInfo.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/git/LvcCommitInfo.java
skinparam packageStyle rectangle

rectangle "LvcCommitInfo.java" <<FileLevel>> as file_LvcCommitInfo {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcCommitInfo {
    component "LvcCommitInfo.java::<b>LvcCommitInfo()</b>" <<FunctionLevel>> as m_1
  }
}

@enduml
```

PlantUML sources: [light theme](LvcCommitInfo_decomposition_light.puml) · [dark theme](LvcCommitInfo_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.git;
```

The record declares no imports; it deliberately has no JGit dependency so that GUI code can hold it without linking repository types.

---

## 3. Class Declaration

```java
public record LvcCommitInfo(String id, String shortId, String message, String description, String author, String time,
                            int subRegionCount, String changes)
{
```

A `public` record, therefore implicitly `final` and extending `java.lang.Record`. The header is the entire API — accessors, `equals`, `hashCode` and `toString` are generated — with no explicit canonical constructor, no validation, no defensive copying and no extra methods.

---

## 4. Instance Fields

```java
String id;
String shortId;
String message;
String description;
String author;
String time;
int subRegionCount;
String changes;
```

| Field | Type | Description |
|-------|------|-------------|
| `id` | `String` | Full commit hash; copied from `RevCommit.getName()` and used as the identity for checkout and delete operations. |
| `shortId` | `String` | Abbreviation derived as `id.substring(0, Math.min(8, id.length()))`; rendered in the history list and accepted as a filter prefix. |
| `message` | `String` | Result of `RevCommit.getShortMessage()`; the entry title and the main filter text. |
| `description` | `String` | Body produced by `commitDescription`: the remainder after the short message, or the whole trimmed message when that prefix test fails; blank when the message is blank. |
| `author` | `String` | Author name from `RevCommit.getAuthorIdent()`; the committer identity is not captured. |
| `time` | `String` | Author instant formatted by `LvcGitHistoryOps.formatCommitTime`, not a raw epoch value. |
| `subRegionCount` | `int` | Region total parsed from the manifest at that commit; `-1` when the blob is missing, unparseable or has no `sites` array. |
| `changes` | `String` | Reserved summary slot; the producer always supplies `""`, and blank values are rendered as "changes unavailable" by the metadata panel. |

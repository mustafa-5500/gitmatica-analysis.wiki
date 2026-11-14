# LvcSemanticScanResult — Software Detailed Design

> **API Documentation:** [LvcSemanticScanResult.md](./LvcSemanticScanResult.md)  
> **Source File:** [LvcSemanticScanResult.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/semantic/LvcSemanticScanResult.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor (six-argument)](#5-constructor-six-argument)
- [6. Constructor (canonical)](#6-constructor-canonical)
- [7. `compare()`](#7-compare)
- [8. `clean()`](#8-clean)
- [9. `dirtyChunks()`](#9-dirtychunks)
- [10. `knownChunks()`](#10-knownchunks)
- [11. `withSamples()`](#11-withsamples)


## Usage

Scan tasks, checkout/clear preflight and the semantic commit task create results with `compare` after they have both a world scan (`LvcCaptureEngine.scanSite`) and the manifest's expected tracked hashes (`LvcSemanticRepository.computeTrackedHashesFromFullObjects`). The type is immutable, so it is built on the thread that performed the scan  -  often inside `LvcWorldAccess.runOnSemanticCaptureWorld`, i.e. the server thread  -  and then read by GUI workflows and task callbacks without further synchronization. Preflight may enrich a result with `withSamples` before it is displayed; all counters are computed at construction or by `compare`, never mutated afterwards.

---

## 1. Overview

The class models the diff between what a project's manifest says should be tracked and what a live-world scan currently sees. It exists as a small immutable record so the scan task, the commit task and the checkout/merge/verifier workflows can share one classification without re-deriving counts from maps each time. `compare` is the production factory: it unions the keys of the expected tracked-hash map, the scanned tracked-hash map and the scan's unknown-chunk set, then assigns each key to exactly one category.

Collaborators and data flow: `LvcCaptureEngine.Result` supplies `trackedHashes()` (scan side, keyed by chunk) and `unknownChunks()`; the repository's `computeTrackedHashesFromFullObjects` supplies the manifest side, optionally excluding block-entity content when the active backend cannot read it; `LvcSemanticScanMismatchSampler` later produces the `LvcSemanticScanMismatch` entries attached with `withSamples`. The invariants are: every union key is counted exactly once, unknown keys are counted only in `unknownChunks`, `samples` is always an immutable non-null list, and the derived methods are pure arithmetic over the six counters.

---

## Decomposition Diagram

Function-level call decomposition for `LvcSemanticScanResult.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/semantic/LvcSemanticScanResult.java
skinparam packageStyle rectangle

rectangle "LvcSemanticScanResult.java" <<FileLevel>> as file_LvcSemanticScanResult {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcSemanticScanResult {
    component "LvcSemanticScanResult.java::<b>LvcSemanticScanResult()</b>" <<FunctionLevel>> as m_1
    component "LvcSemanticScanResult.java::<b>clean()</b>" <<FunctionLevel>> as m_2
    component "LvcSemanticScanResult.java::<b>compare()</b>" <<FunctionLevel>> as m_3
    component "LvcSemanticScanResult.java::<b>dirtyChunks()</b>" <<FunctionLevel>> as m_4
    component "LvcSemanticScanResult.java::<b>knownChunks()</b>" <<FunctionLevel>> as m_5
    component "LvcSemanticScanResult.java::<b>withSamples()</b>" <<FunctionLevel>> as m_6
  }
}

cloud "contains()" as ext_2
cloud "of()" as ext_1

m_1 --> ext_1
m_2 <--> m_4
m_3 --> ext_2
m_3 <--> m_1
m_6 <--> m_1
@enduml
```

PlantUML sources: [light theme](LvcSemanticScanResult_decomposition_light.puml) · [dark theme](LvcSemanticScanResult_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.semantic;
```

```java
import java.util.HashSet;
import java.util.List;
import java.util.Map;
import java.util.Objects;
import java.util.Set;
import me.arnavpmr.lvc.capture.LvcCaptureEngine;
```

- `java.util.HashSet`, `Set`  -  building the union of chunk keys in `compare`.
- `java.util.List`  -  the `samples` component and its copy.
- `java.util.Map`  -  expected and scanned tracked-hash inputs.
- `java.util.Objects`  -  `equals` for hash comparison.
- `me.arnavpmr.lvc.capture.LvcCaptureEngine`  -  `LvcCaptureEngine.Result` is the scan-side input.

---

## 3. Class Declaration

```java
public record LvcSemanticScanResult(String siteId, int unchangedChunks, int changedChunks, int addedChunks,
                                    int removedChunks, int unknownChunks, List<LvcSemanticScanMismatch> samples)
{
```

A public record: the seven components are the complete value, equality and `toString` are generated, and the compact constructor is the only place where the list is normalized. The type is implicitly final and cannot be extended.

---

## 4. Instance Fields

```java
String siteId;
int unchangedChunks;
int changedChunks;
int addedChunks;
int removedChunks;
int unknownChunks;
List<LvcSemanticScanMismatch> samples;
```

| Field | Type | Description |
|-------|------|-------------|
| `siteId` | `String` | Site that was compared; informational, copied from `compare`. |
| `unchangedChunks` | `int` | Chunks with equal expected and scanned tracked hashes. |
| `changedChunks` | `int` | Chunks present on both sides with different hashes. |
| `addedChunks` | `int` | Chunks only the scan produced. |
| `removedChunks` | `int` | Chunks only the manifest holds. |
| `unknownChunks` | `int` | Chunks the scan could not read; excluded from all known counts. |
| `samples` | `List<LvcSemanticScanMismatch>` | Immutable mismatch details; empty for a plain `compare` result. |

---

## 5. Constructor (six-argument)

```java
public LvcSemanticScanResult(String siteId, int unchangedChunks, int changedChunks, int addedChunks,
                             int removedChunks, int unknownChunks)
```

Overload used when no mismatch samples are available. It delegates to the canonical constructor with `List.of()`, so it inherits the defensive copy and the non-null guarantee and performs no validation of the counter values (negative counts are accepted, though no production path produces them).

---

## 6. Constructor (canonical)

```java
public LvcSemanticScanResult
```

Compact canonical constructor declared after the six-argument overload. Its only statement is `samples = List.copyOf(samples)`, which throws `NullPointerException` for a null list or a null element and replaces the caller's list with an immutable copy; the remaining components are assigned by the compiler in declaration order. Because of this copy, a result never observes later mutations of the list passed to `withSamples` or to this constructor.

---

## 7. `compare()`

```java
public static LvcSemanticScanResult compare(String siteId, Map<String, String> expectedTrackedHashes,
                                            LvcCaptureEngine.Result scan)
```

Creates a `HashSet`, adds the key sets of `expectedTrackedHashes` and `scan.trackedHashes()`, adds `scan.unknownChunks()`, and then walks the union. Each key is resolved in this order: membership in `unknownChunks()` increments `unknown` and skips the rest; otherwise `expectedTrackedHashes.get(key)` and `scan.trackedHashes().get(key)` are compared, with null-on-expected meaning `added`, null-on-scan meaning `removed`, `Objects.equals` meaning `unchanged`, and the remainder `changed`. The result is constructed through the six-argument overload, so `samples` starts empty. It performs no map validation and performs no I/O; the scan's `fullHashes` map is deliberately ignored because tracked hashes are the comparison level.

---

## 8. `clean()`

```java
public boolean clean()
```

Combines the two failure dimensions: `dirtyChunks() == 0` and `unknownChunks == 0`. Unknown chunks count as not clean even when every readable chunk matches, because the manifest cannot be confirmed against an unreadable region. It has no side effects and is the predicate used by checkout, clear-area and verifier start workflows.

---

## 9. `dirtyChunks()`

```java
public int dirtyChunks()
```

Returns `changedChunks + addedChunks + removedChunks`. These are the chunks whose stored content no longer matches the world or that exist on only one side; `unknownChunks` is excluded because those chunks were not compared. The addition is plain `int` arithmetic with no saturation.

---

## 10. `knownChunks()`

```java
public int knownChunks()
```

Returns `unchangedChunks + changedChunks + addedChunks + removedChunks`, the number of union keys that received a definite classification. It equals the union size minus `unknownChunks`, and scan logging uses it as the count of chunks that were actually compared.

---

## 11. `withSamples()`

```java
public LvcSemanticScanResult withSamples(List<LvcSemanticScanMismatch> samples)
```

Constructs a new result from `siteId`, all five existing counters and the supplied list, leaving the receiver unchanged. The canonical constructor copies the list, so the returned instance is independent of the argument; a null argument or null element fails with `NullPointerException`. Checkout and clear-area preflight call this once with the sampler's bounded output.

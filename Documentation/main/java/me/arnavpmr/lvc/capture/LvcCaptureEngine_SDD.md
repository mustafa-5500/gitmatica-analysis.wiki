# LvcCaptureEngine — Software Detailed Design

> **API Documentation:** [LvcCaptureEngine.md](./LvcCaptureEngine.md)  
> **Source File:** [LvcCaptureEngine.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/capture/LvcCaptureEngine.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Constructor](#4-constructor)
- [5. `captureSite()` (Path)](#5-capturesite-path)
- [6. `scanSite()`](#6-scansite)
- [7. `captureSite()` (session)](#7-capturesite-session)
- [8. `Result` (record)](#8-result-record)
- [9. `Result()` (constructor)](#9-result-constructor)
- [10. `Result()` (constructor: full hashes)](#10-result-constructor-full-hashes)
- [11. `Result()` (constructor: full hashes, unknown chunks)](#11-result-constructor-full-hashes-unknown-chunks)


## Usage

`LvcCaptureEngine` is the only place that assembles the capture pipeline from its parts: it pairs a planned site (`LvcSiteWorkPlan`) with a world reader (`LvcWorldReader`), an optional object sink, and the two behavior flags that distinguish a committing capture from a read-only scan. `LvcSemanticRepository` calls `captureSite` and `scanSite` around every commit, checkout, and dirty check, and the semantic tasks reach them through it; all of these run on a worker task thread, and the engine simply blocks that thread until every planned chunk has been processed. It holds no state, performs no scheduling, and leaves the caller responsible for providing a reader that matches the site's dimension.

---

## 1. Overview

The engine is a thin façade over `LvcCaptureSession`. Its job is to fix the two policies that callers must not vary independently: whether objects are written and fully hashed (a capture), and whether an unreadable chunk aborts the operation or is merely recorded (a tolerance flag). By exposing exactly two public methods with the flags already bound, it keeps `LvcCaptureSession`  -  which knows about object encoding, block-entity reads, and progress counters  -  reusable without letting call sites invent inconsistent combinations.

Three collaborators matter. `LvcSiteWorkPlan.create` turns the manifest site and placement into the ordered chunk list and origin. `LvcCaptureSession` owns the per-chunk loop, the `LvcWorldReader` calls, and the hash maps. `LvcChunkStore.writeObjectIfMissing` is the full-capture object sink: the engine wraps it in a `LvcCaptureSession.ObjectIdResolver`, so the session computes `sha256` object ids and hands the encoded bytes to the store, which returns the id it stored. A scan uses a `null` resolver and never encodes storage bytes, which is why its `Result` carries only tracked hashes.

Invariants enforced here:

- **Full capture consistency**  -  a capture always supplies a resolver and enables full hashing, so `fullHashes` and `trackedHashes` end up keyed identically; `Result` re-checks that invariant.
- **Scan is read-only**  -  `scanSite` passes `null` for the resolver and disables full hashing, so no repository path is touched and no object bytes are produced.
- **Unknown chunks are a policy choice**  -  capture fails on the first unreadable tracked position (`LvcUserActionException.Reason.TRACKED_CHUNK_UNREADABLE`), while scan records the chunk key and continues.
- **Synchronous drain**  -  the private overload runs `processNextChunk` until `isComplete()`, so the method returns only after the whole site is done or an exception escapes.

Nested types: `Result`  -  an immutable `record(Map<String, String> fullHashes, Map<String, String> trackedHashes, Set<String> unknownChunks)` with a validating compact constructor and two convenience constructors.

---

## Decomposition Diagram

Function-level call decomposition for `LvcCaptureEngine.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/capture/LvcCaptureEngine.java
skinparam packageStyle rectangle

rectangle "LvcCaptureEngine.java" <<FileLevel>> as file_LvcCaptureEngine {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcCaptureEngine {
    component "LvcCaptureEngine.java::<b>LvcCaptureEngine()</b>" <<FunctionLevel>> as m_1
    component "LvcCaptureEngine.java::<b>Result()</b>" <<FunctionLevel>> as m_2
    component "LvcCaptureEngine.java::<b>captureSite()</b>" <<FunctionLevel>> as m_3
    component "LvcCaptureEngine.java::<b>scanSite()</b>" <<FunctionLevel>> as m_4
  }
}

cloud "LvcCaptureSession()" as ext_1
cloud "create()" as ext_2
cloud "isComplete()" as ext_3
cloud "processNextChunk()" as ext_4
cloud "result()" as ext_5

m_3 --> ext_1
m_3 --> ext_2
m_3 --> ext_3
m_3 --> ext_4
m_3 --> ext_5
m_4 <--> m_3
@enduml
```

PlantUML sources: [light theme](LvcCaptureEngine_decomposition_light.puml) · [dark theme](LvcCaptureEngine_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.capture;
```

```java
import java.io.IOException;
import java.nio.file.Path;
import java.util.Map;
import java.util.Set;
import me.arnavpmr.lvc.model.LvcManifest;
import me.arnavpmr.lvc.model.LvcSitePlacement;
import me.arnavpmr.lvc.storage.LvcChunkStore;
```

- `java.io.IOException`  -  the checked failure surface of both public methods, propagated from the session's world and object writes.
- `java.nio.file.Path`  -  repository root typed into the object sink.
- `java.util.Map`, `java.util.Set`  -  the payload types of `Result`.
- `me.arnavpmr.lvc.model.LvcManifest`, `LvcSitePlacement`  -  the site and placement describing what to capture.
- `me.arnavpmr.lvc.storage.LvcChunkStore`  -  the content-addressed writer used as the full-capture resolver.

`LvcSiteWorkPlan` and `LvcCaptureSession` live in the same package and need no import; their types appear only in the private overload and its method body.

---

## 3. Class Declaration

```java
public final class LvcCaptureEngine
{
```

`final` with a private constructor and only static methods: a stateless utility façade. The nested `Result` record is the only type it publishes, and it is the return type that both public methods share.

---

## 4. Constructor

```java
private LvcCaptureEngine()
```

Empty private constructor that prevents instantiation; the class has no fields to initialize and no configuration to capture.

---

## 5. `captureSite()` (Path)

```java
public static Result captureSite(Path repositoryDirectory, LvcManifest.Site site, LvcSitePlacement placement,
                                     LvcWorldReader worldReader) throws IOException
```

Delegates to the private overload with a lambda resolver `(objectId, bytes) -> LvcChunkStore.writeObjectIfMissing(repositoryDirectory, objectId, bytes)`, `allowUnknownChunks = false`, and `computeFullHashes = true`. The resolver returns the object id it stored, which the session compares with the id it computed; `LvcChunkStore` returns the input id, so the comparison always succeeds for this sink. Because unknown chunks are not tolerated, the first tracked position the reader cannot serve aborts the capture with `LvcUserActionException` (an `IOException` subtype carrying `TRACKED_CHUNK_UNREADABLE`), and any object-write failure propagates as a plain `IOException`. Objects already on disk are left untouched, so re-capturing unchanged chunks performs no writes.

---

## 6. `scanSite()`

```java
public static Result scanSite(LvcManifest.Site site, LvcSitePlacement placement,
                                  LvcWorldReader worldReader) throws IOException
```

Delegates with `null` as the resolver, `allowUnknownChunks = true`, and `computeFullHashes = false`, which is the combination `LvcCaptureSession` accepts without an object sink. For each planned chunk the session reads only block states and block-entity NBT, encodes the tracked content, and records a tracked hash; when `canReadAt` returns `false` for any tracked position the whole chunk is skipped and its `LvcChunkCoordinate.key()` is added to `unknownChunks`. The resulting `Result` therefore has an empty `fullHashes` map, tracked hashes for readable chunks, and no side effects on the repository.

---

## 7. `captureSite()` (session)

```java
private static Result captureSite(LvcManifest.Site site, LvcSitePlacement placement,
                                      LvcWorldReader worldReader, LvcCaptureSession.ObjectIdResolver objectIdResolver,
                                      boolean allowUnknownChunks, boolean computeFullHashes) throws IOException
```

The shared implementation. It first calls `LvcSiteWorkPlan.create(site, placement)` (which plans the 16×16×16 chunk grid and copies the masks), then constructs `new LvcCaptureSession(plan, worldReader, objectIdResolver, allowUnknownChunks, computeFullHashes)`, then drains it with `while (!session.isComplete()) session.processNextChunk();` before returning `session.result()`. The session constructor throws `IllegalArgumentException` when `computeFullHashes` is set without a resolver, but neither public entry point can reach that state. There is no chunk budget, no progress callback, and no exception wrapping: the first `IOException` from a reader or resolver escapes directly, and the partially processed session is discarded with its local hash maps.

---

## 8. `Result` (record)

```java
public record Result(Map<String, String> fullHashes, Map<String, String> trackedHashes, Set<String> unknownChunks)
```

Nested immutable result of one capture or scan. Keys are the chunk key strings produced by `LvcChunkCoordinate.key()` (`x,y,z`), values are object ids of the form `sha256:<64 lowercase hex>`; `unknownChunks` holds chunk keys skipped for lack of readable data. The component maps start as the session's `TreeMap`s (sorted by key string), but the compact constructor replaces them with `Map.copyOf`, so even that ordering is not part of the contract. Consumers read `fullHashes` for object references, `trackedHashes` for dirty comparisons (see `LvcSemanticScanResult.compare`), and `unknownChunks` to decide whether a scan was complete.

---

## 9. `Result()` (constructor)

```java
public Result
```

Compact canonical constructor. It snapshots the components with `Map.copyOf(fullHashes)`, `Map.copyOf(trackedHashes)`, and `Set.copyOf(unknownChunks)`, which throws `NullPointerException` for a null argument or a null key/value. It then validates the cross-field rule: when `fullHashes` is non-empty, its key set must equal `trackedHashes`'s key set, otherwise it throws `IllegalArgumentException("LVC capture full hashes and tracked hashes must have matching keys")`. The emptiness guard is deliberate  -  a scan legitimately has no full hashes, and its tracked hashes must still be accepted. Hash values are only checked for null, not for the `sha256:` format; that validation lives in `LvcManifest`.

---

## 10. `Result()` (constructor: full hashes)

```java
public Result(Map<String, String> fullHashes)
```

Convenience constructor that delegates to the canonical form with the same map for `fullHashes` and `trackedHashes` and `Set.of()` for unknown chunks. It exists so callers holding only a manifest site's full hashes can build an expected result without repeating the map; `LvcSemanticRepositoryLifecycleIntegrationTest` uses it exactly that way. Because both components share one map instance, the key-set check in the canonical constructor can never fail.

---

## 11. `Result()` (constructor: full hashes, unknown chunks)

```java
public Result(Map<String, String> fullHashes, Set<String> unknownChunks)
```

Convenience constructor that delegates to the canonical form with `fullHashes` serving as both hash maps and the supplied set as `unknownChunks`, covering a full capture that wants to flag skipped chunks while keeping the hashes it computed. No production caller uses this overload today; `LvcCaptureSession.result()` always passes the three components explicitly, and the one-argument overload covers the test usage.

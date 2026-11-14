# LvcManifest — Software Detailed Design

> **API Documentation:** [LvcManifest.md](./LvcManifest.md)  
> **Source File:** [LvcManifest.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/model/LvcManifest.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `create()`](#6-create)
- [7. `validate()`](#7-validate)
- [8. `site()`](#8-site)
- [9. `withSiteFullHashes()`](#9-withsitefullhashes)
- [10. `withSiteHashRefs()`](#10-withsitehashrefs)
- [11. `withSite()`](#11-withsite)
- [12. `requireEquals()`](#12-requireequals)
- [13. `requireNotNull()`](#13-requirenotnull)
- [14. `requireNotBlank()`](#14-requirenotblank)
- [15. `validateVector()`](#15-validatevector)
- [16. `Content` (record)](#16-content-record)
- [17. `Content()` (constructor)](#17-content-constructor)
- [18. `defaultContent()`](#18-defaultcontent)
- [19. `validate()` (Content)](#19-validate-content)
- [20. `Site` (record)](#20-site-record)
- [21. `Site()` (constructor)](#21-site-constructor)
- [22. `Site()` (5 arguments)](#22-site-5-arguments)
- [23. `Site()` (6 arguments)](#23-site-6-arguments)
- [24. `withFullHashes()`](#24-withfullhashes)
- [25. `withHashRefs()`](#25-withhashrefs)
- [26. `withName()`](#26-withname)
- [27. `withRegions()`](#27-withregions)
- [28. `trackedHashesForComparison()`](#28-trackedhashesforcomparison)
- [29. `validate()` (Site)](#29-validate-site)
- [30. `Region` (record)](#30-region-record)
- [31. `Region()` (constructor)](#31-region-constructor)
- [32. `validate()` (Region)](#32-validate-region)
- [33. `normalizeHashIndexPath()`](#33-normalizehashindexpath)


## Usage

Manifests are decoded from `lvc.json` when a project is opened and re-read inside capture, merge and checkout work, so the type sits at the centre of every repository operation. `LvcManifestJsonCodec` builds instances from JSON, `LvcSemanticRepository.hydrateHashIndexes` fills each site's hash maps from the per-site hash-index files and re-validates the result, and `LvcSemanticMergeEngine` builds merged manifests with the canonical constructor while capture code uses the `with*` copies. Instances are immutable values: all collections are copied into unmodifiable form, there is no lazy state, and nothing synchronizes, so a manifest can be shared across the client thread and the background task threads.

---

## 1. Overview

`LvcManifest` is the authoritative description of an LVC project: the format tag, the project name, an internal content descriptor and the list of sites with their regions and per-chunk hash references. It also owns the validation rules for everything below it (site ids, region bounds, chunk keys, hash prefixes and tracked/full key-set equality), which keeps malformed repository state from propagating into capture, merge or checkout code. The record is deliberately passive: the canonical constructor only performs defensive copies and defaulting, and validation is an explicit call the decoding and mutation paths invoke.

The type protects three invariants. First, every manifest that consumers accept has format `lvc-manifest-v1`, a non-blank name and at least internally consistent sites. Second, collections are unmodifiable after construction, so a shared manifest cannot be mutated by accident. Third, the JSON representation is a subset: `LvcManifestJsonCodec` writes only `format`, `name` and per-site id/name/dimension/regions/hash_index, while the hash maps live in `.lvcidx` files and are hydrated on read, which is why `trackedHashes` may legitimately be empty on a freshly decoded site.

Nested types:
- `Content`  -  internal content-format descriptor (`chunkFormat`, `hashIndexFormat`, `hash`, `chunkSize`); always defaulted by the constructor and never serialized in the current format.
- `Site`  -  one site's metadata (`id`, `name`, `dimension`, `regions`, `hashIndex`, `fullHashes`, `trackedHashes`), including the hash-index path normalization.
- `Region`  -  a box in site-local block coordinates (`id`, `name`, `min`, `size`).

---

## Decomposition Diagram

Function-level call decomposition for `LvcManifest.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/model/LvcManifest.java
skinparam packageStyle rectangle

rectangle "LvcManifest.java" <<FileLevel>> as file_LvcManifest {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcManifest {
    component "LvcManifest.java::<b>LvcManifest()</b>" <<FunctionLevel>> as m_1
    component "LvcManifest.java::<b>Region()</b>" <<FunctionLevel>> as m_2
    component "LvcManifest.java::<b>Site()</b>" <<FunctionLevel>> as m_3
    component "LvcManifest.java::<b>create()</b>" <<FunctionLevel>> as m_4
    component "LvcManifest.java::<b>defaultContent()</b>" <<FunctionLevel>> as m_5
    component "LvcManifest.java::<b>normalizeHashIndexPath()</b>" <<FunctionLevel>> as m_6
    component "LvcManifest.java::<b>requireEquals()</b>" <<FunctionLevel>> as m_7
    component "LvcManifest.java::<b>requireNotBlank()</b>" <<FunctionLevel>> as m_8
    component "LvcManifest.java::<b>requireNotNull()</b>" <<FunctionLevel>> as m_9
    component "LvcManifest.java::<b>site()</b>" <<FunctionLevel>> as m_10
    component "LvcManifest.java::<b>trackedHashesForComparison()</b>" <<FunctionLevel>> as m_11
    component "LvcManifest.java::<b>validate()</b>" <<FunctionLevel>> as m_12
    component "LvcManifest.java::<b>validateVector()</b>" <<FunctionLevel>> as m_13
    component "LvcManifest.java::<b>withFullHashes()</b>" <<FunctionLevel>> as m_14
    component "LvcManifest.java::<b>withHashRefs()</b>" <<FunctionLevel>> as m_15
    component "LvcManifest.java::<b>withName()</b>" <<FunctionLevel>> as m_16
    component "LvcManifest.java::<b>withRegions()</b>" <<FunctionLevel>> as m_17
    component "LvcManifest.java::<b>withSite()</b>" <<FunctionLevel>> as m_18
    component "LvcManifest.java::<b>withSiteFullHashes()</b>" <<FunctionLevel>> as m_19
    component "LvcManifest.java::<b>withSiteHashRefs()</b>" <<FunctionLevel>> as m_20
  }
}

cloud "defaultHashIndexPath()" as ext_3
cloud "getValue()" as ext_5
cloud "id()" as ext_1
cloud "normalize()" as ext_6
cloud "of()" as ext_2
cloud "parse()" as ext_4

m_1 <--> m_5
m_1 <--> m_4
m_1 <--> m_1
m_1 <--> m_12
m_1 --> m_7
m_1 --> m_8
m_1 <--> m_9
m_1 --> ext_1
m_1 <--> m_10
m_1 <--> m_19
m_1 <--> m_20
m_1 <--> m_15
m_1 <--> m_18
m_1 --> m_13
m_1 --> ext_2
m_1 --> m_3
m_1 <--> m_6
m_1 --> ext_3
m_1 <--> m_14
m_1 <--> m_16
m_1 <--> m_17
m_1 <--> m_11
m_1 --> ext_4
m_1 --> ext_5
m_1 --> m_2
m_1 --> ext_6
m_2 <--> m_12
m_2 --> m_8
m_2 --> m_13
m_4 <--> m_1
m_4 <--> m_5
m_4 <--> m_12
m_5 --> ext_2
m_6 --> m_8
m_6 --> ext_2
m_6 --> ext_6
m_10 --> ext_1
m_12 --> m_8
m_12 --> m_13
m_14 <--> m_15
m_15 --> m_3
m_16 --> m_3
m_17 --> m_3
m_18 --> m_8
m_18 <--> m_9
m_18 --> ext_1
m_18 <--> m_1
m_18 <--> m_12
m_19 <--> m_20
m_20 --> ext_1
m_20 <--> m_15
m_20 <--> m_1
m_20 <--> m_12
@enduml
```

PlantUML sources: [light theme](LvcManifest_decomposition_light.puml) · [dark theme](LvcManifest_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.model;
```

```java
import java.nio.file.Path;
import java.util.HashSet;
import java.util.List;
import java.util.Map;
import java.util.Objects;
import java.util.Set;
import java.util.TreeMap;
import com.google.gson.annotations.SerializedName;
```

- `java.nio.file.Path`  -  normalizes and confines the stored `hash_index` path in `normalizeHashIndexPath`.
- `java.util.HashSet`, `java.util.Set`  -  duplicate-id detection for sites and regions.
- `java.util.List`, `java.util.Map`  -  component types for the site/region/hash collections.
- `java.util.Objects`  -  null checks, `Objects.equals` comparison, and `List.copyOf`/`TreeMap` guards.
- `java.util.TreeMap`  -  gives hash maps a deterministic (chunk-key sorted) iteration order.
- `com.google.gson.annotations.SerializedName`  -  records the JSON field names Gson uses for these components: `hash_index` is still serialized by `LvcManifestJsonCodec`, while `chunk_format`, `hash_index_format` and `chunk_size` only document the legacy content block that `hasLegacySerializedContent` detects and `decode` ignores.
- `java.util.ArrayList` and `java.util.Collections` are used fully qualified in the body (updated-site lists and unmodifiable map copies) and are therefore not imported.

The package has no Minecraft or JGit dependency, which lets codecs, merge engines and tests use the manifest without loading game classes.

---

## 3. Class Declaration

```java
public record LvcManifest(
        String format,
        String name,
        Content content,
        List<Site> sites)
{
```

A `public` record: all four components are final and exposed through implicit accessors, and the type is not extensible because records are implicitly `final`. There is no interface or base class; behaviour is limited to validation and immutable-copy helpers, and the three nested records are the only composite types in the file.

---

## 4. Instance Fields

```java
public static final String FORMAT;
public static final String CHUNK_FORMAT;
private final String format;
private final String name;
private final Content content;
private final List<Site> sites;
```

| Field | Type | Description |
|-------|------|-------------|
| `FORMAT` | `String` | Constant format tag `"lvc-manifest-v1"`; `validate()` requires equality. |
| `CHUNK_FORMAT` | `String` | Constant alias of `LvcContentFormat.CHUNK_FORMAT` (`"lvcchunk-raw-v1"`). |
| `format` | `String` | Record component for the on-disk format tag; immutable after construction. |
| `name` | `String` | Record component for the project name; validated non-blank. |
| `content` | `Content` | Record component for the content descriptor; always replaced by `Content.defaultContent()` in the constructor. |
| `sites` | `List<Site>` | Record component for the site list; unmodifiable copy, order preserved. |

The four component fields are the private final fields generated for the record header; their public accessors are implicit and are not documented separately.

---

## 5. Constructor

```java
public LvcManifest
```

Compact canonical constructor. It first overwrites `content` with `Content.defaultContent()`, discarding whatever the caller or the JSON decoder supplied, then stores `List.copyOf(Objects.requireNonNull(sites, "sites"))`, so a null list fails with `NullPointerException` and the stored list is unmodifiable. It does not call `validate()`, deliberately allowing merge and JSON code to assemble a manifest from parts and validate once at the end. Because `format`, `name` and `sites` are left untouched, an invalid manifest can exist temporarily and must be rejected by the caller.

---

## 6. `create()`

```java
public static LvcManifest create(String name, List<Site> sites)
```

Validating factory used for project creation. It builds `new LvcManifest(FORMAT, name, Content.defaultContent(), sites)` and immediately calls `validate()`, so the format tag, the default content block and the site list are all checked before the instance escapes. `LvcSemanticRepository.initProject`, `initProjectFromCapture` and `initEmptyProject` use it to obtain the initial manifest. A blank name, a null site list or a duplicate site id throws `IllegalArgumentException` from the delegated checks.

---

## 7. `validate()`

```java
public LvcManifest validate()
```

Checks the manifest in a fixed order and returns `this` to allow chaining. It requires `format` to equal `FORMAT` (`requireEquals`), a non-blank `name`, a non-null `content` whose private `Content.validate()` passes, and a non-null `sites` list, then iterates the sites: each `Site.validate()` runs and each id must be new to a local `HashSet`, otherwise `Duplicate LVC site id: <id>` is thrown. All failures are `IllegalArgumentException`. The method mutates nothing, so it is idempotent and safe to call on a shared instance.

---

## 8. `site()`

```java
public Site site(String siteId)
```

Performs a linear scan over `sites` and returns the first site whose `id()` equals `siteId`. It deliberately does not null-check the argument, because a null id simply matches nothing. On a miss it throws `IllegalArgumentException("Unknown LVC site id: " + siteId)`, which callers such as `LvcTrackingOverlayService` let propagate as a programming or repository error rather than a user-facing message. Manifests have few sites, so no index is kept.

---

## 9. `withSiteFullHashes()`

```java
public LvcManifest withSiteFullHashes(String siteId, Map<String, String> fullHashes)
```

One-line delegate to `withSiteHashRefs(siteId, fullHashes, fullHashes)`. It exists so a caller with one hash map per site can satisfy `Site.validate()`'s key-set equality rule by construction instead of repeating the argument. The returned manifest is already validated by the delegate.

---

## 10. `withSiteHashRefs()`

```java
public LvcManifest withSiteHashRefs(String siteId, Map<String, String> fullHashes, Map<String, String> trackedHashes)
```

Copies the site list into a new `ArrayList` sized to the current list, replacing the matching site with `site.withHashRefs(fullHashes, trackedHashes)` and keeping every other site in order, while a `replaced` flag tracks whether any site matched. It throws `IllegalArgumentException("Unknown LVC site id: " + siteId)` when nothing matched, then rebuilds the manifest with the same `format`, `name` and `content` and calls `validate()` before returning. That final validation is where malformed chunk keys, non-`sha256` hash values or mismatched tracked/full key sets surface. Repository capture code calls this after each scan or commit.

---

## 11. `withSite()`

```java
public LvcManifest withSite(String siteId, Site updatedSite)
```

Replaces one site with a caller-supplied instance. It validates the arguments up front (`requireNotBlank(siteId, "site id")`, `requireNotNull(updatedSite, "updated site")`) and rejects an id mismatch with `IllegalArgumentException("Updated LVC site id does not match target site id: " + siteId)`. The same replace-and-flag loop as `withSiteHashRefs` runs, an unknown id throws, and the result is validated, so a replacement with blank region names or inconsistent hashes cannot enter a manifest. `LvcSemanticRepository.updateSiteAreasFromCapture` uses it to swap in a site whose regions changed and whose hash references were just refreshed by a capture.

---

## 12. `requireEquals()`

```java
private static void requireEquals(String expected, String actual, String label)
```

Small static guard shared by the format and content checks. It compares with `Objects.equals`, so null-safe, and throws `IllegalArgumentException("Invalid LVC " + label + ": " + actual)` on mismatch. The actual value is concatenated into the message without quoting, and a null value appears as `null`, which makes decode failures on hand-edited `lvc.json` files diagnosable.

---

## 13. `requireNotNull()`

```java
private static <T> T requireNotNull(T value, String label)
```

Generic null guard that throws `IllegalArgumentException("LVC " + label + " must not be null")` and otherwise returns the value unchanged. Returning the value is what enables the compact `requireNotNull(content, "content").validate()` and `requireNotNull(updatedSite, "updated site")` call sites. It is used instead of `Objects.requireNonNull` wherever the failure should surface as a manifest validation error rather than a `NullPointerException`.

---

## 14. `requireNotBlank()`

```java
private static void requireNotBlank(String value, String label)
```

Rejects null or blank strings using `value.isBlank()`, throwing `IllegalArgumentException("LVC " + label + " must not be blank")`. Call sites cover the project name, site id/name/dimension, region id/name and the stored `hash_index`, so whitespace-only metadata cannot pass validation even though the records accept it at construction time.

---

## 15. `validateVector()`

```java
private static void validateVector(List<Integer> vector, String label, boolean positive)
```

Validates a three-element coordinate vector in two stages: first the list shape (null or `size() != 3` gives `LVC <label> must have three coordinates`), then each element for null and, when `positive` is `true`, for values `<= 0` (`LVC <label> contains an invalid coordinate`). Region minimums pass `positive = false`, so negative and zero corners are legal; region sizes and content chunk sizes pass `true`. Using one helper for all three call sites keeps the error wording and the three-coordinate rule identical everywhere.

---

## 16. `Content` (record)

```java
public record Content(
        @SerializedName("chunk_format") String chunkFormat,
        @SerializedName("hash_index_format") String hashIndexFormat,
        String hash,
        @SerializedName("chunk_size") List<Integer> chunkSize)
```

Nested record holding the content-format descriptor. It is effectively a constant in this format version: `LvcManifest`'s constructor replaces any supplied value with `defaultContent()`, and `LvcManifestJsonCodec` serializes only `format`, `name` and `sites`, so the `@SerializedName` names are documentation of the legacy serialized shape rather than active mappings. The record still carries its own validation so that a content block built by other code (or rehydrated by a future codec) is checked before use.

---

## 17. `Content()` (constructor)

```java
public Content
```

Compact canonical constructor that copies `chunkSize` via `List.copyOf(Objects.requireNonNull(chunkSize, "chunkSize"))`. That rejects a null list and null elements with `NullPointerException` and leaves an unmodifiable list behind, which is important because the component is exposed directly by the implicit accessor. No format checks run here; they are deferred to `validate()` so that decoding can construct first and report a single validation error.

---

## 18. `defaultContent()`

```java
public static Content defaultContent()
```

Returns a fresh `Content` built from `LvcContentFormat.CHUNK_FORMAT`, `LvcContentFormat.HASH_INDEX_FORMAT` and `LvcContentFormat.HASH_ALGORITHM`, plus `List.of(LvcChunk.DEFAULT_SIZE, LvcChunk.DEFAULT_SIZE, LvcChunk.DEFAULT_SIZE)`. It is called by the `LvcManifest` compact constructor on every instantiation and by `LvcManifestJsonCodec.decode`, so all manifests in a repository share the same content descriptor. A new instance is returned each time; the list is immutable, so sharing would also be safe.

---

## 19. `validate()` (Content)

```java
private void validate()
```

Private check reached only through `LvcManifest.validate()`. It requires `chunkFormat` to equal `LvcManifest.CHUNK_FORMAT`, `hashIndexFormat` to equal `LvcContentFormat.HASH_INDEX_FORMAT` and `hash` to equal `LvcContentFormat.HASH_ALGORITHM`, then runs `validateVector(chunkSize, "chunk size", true)` so every axis is strictly positive. Failures are `IllegalArgumentException` labelled with the field (`chunk format`, `hash index format`, `hash`, `chunk size`). Since the enclosing constructor always installs defaults, the check currently only guards code that constructs `Content` and validates it directly.

---

## 20. `Site` (record)

```java
public record Site(
        String id,
        String name,
        String dimension,
        List<Region> regions,
        @SerializedName("hash_index") String hashIndex,
        Map<String, String> fullHashes,
        Map<String, String> trackedHashes)
```

Nested record for one site. It bundles identity (`id`, `name`), the dimension the site lives in, its regions, the repository-relative hash-index path and the two per-chunk hash maps. The `@SerializedName("hash_index")` name matches the field written by `LvcManifestJsonCodec`'s private `SiteJson` view. The compact constructor owns path defaulting/normalization and defensive copying, while `validate()` owns the semantic rules, so an instance can be built cheaply and validated later by the enclosing manifest.

---

## 21. `Site()` (constructor)

```java
public Site
```

Compact canonical constructor, executed in three steps. It first computes `hashIndex = normalizeHashIndexPath(hashIndex != null ? hashIndex : LvcContentFormat.defaultHashIndexPath(id))`, which both defaults the path to `indexes/<id>.lvcidx` and rejects unsafe ids, absolute paths, `..` prefixes and non-`.lvcidx` suffixes. It then copies `regions` with `List.copyOf` and copies both hash maps into `Collections.unmodifiableMap(new TreeMap<>(...))`, defaulting a null `trackedHashes` to `Map.of()`; `TreeMap` gives deterministic ordering and rejects null keys. A null `id` reaches `defaultHashIndexPath` only when `hashIndex` is also null and fails with `NullPointerException`, while null `regions`/`fullHashes` fail the same way.

---

## 22. `Site()` (5 arguments)

```java
public Site(String id, String name, String dimension, List<Region> regions, Map<String, String> fullHashes)
```

Convenience constructor delegating to the canonical form with `LvcContentFormat.defaultHashIndexPath(id)` and with `fullHashes` passed as both hash maps. Project selection code (`LvcProjectSelectionStorage.createMainSiteFromSelection`) and integration fixtures use it, because at that point both maps hold the same references — often both empty before the first capture. The delegated constructor still normalizes the derived path and copies every collection.

---

## 23. `Site()` (6 arguments)

```java
public Site(String id, String name, String dimension, List<Region> regions, String hashIndex, Map<String, String> fullHashes)
```

Convenience constructor for callers that need an explicit hash-index path, delegating to the canonical form with `hashIndex` and `fullHashes` mirrored into `trackedHashes`. It is the shape `LvcManifestJsonCodec.decode` uses when rebuilding a site from JSON, where `hash_index` is present but the hash maps are not. Normalization and copying happen in the canonical constructor, so an invalid path fails here.

---

## 24. `withFullHashes()`

```java
public Site withFullHashes(Map<String, String> fullHashes)
```

Returns `withHashRefs(fullHashes, fullHashes)`: a copy with both maps replaced by the same map. It exists so callers holding only full-object hashes do not have to repeat the argument, and it guarantees the key-set equality that `Site.validate()` enforces for non-empty tracked hashes. The copy is created through the canonical constructor, so maps are re-sorted and re-wrapped.

---

## 25. `withHashRefs()`

```java
public Site withHashRefs(Map<String, String> fullHashes, Map<String, String> trackedHashes)
```

Builds a new `Site` from `this.id`, `this.name`, `this.dimension`, `this.regions`, `this.hashIndex` and the supplied maps. It performs no comparison or validation of the maps, which is intentional: hydration and merge code assemble references first and validate once through `LvcManifest.validate()`. The canonical constructor still copies and sorts the maps and re-normalizes the already-normalized path (a cheap idempotent operation).

---

## 26. `withName()`

```java
public Site withName(String name)
```

Returns a copy with only the display name changed, carrying over id, dimension, regions, hash path and both hash maps. The new name is not checked, so renaming to whitespace succeeds here and fails later in `Site.validate()`; callers that need immediate feedback must validate the enclosing manifest. This keeps the `with*` family free of partial validation rules.

---

## 27. `withRegions()`

```java
public Site withRegions(List<Region> regions)
```

Returns a copy with the region list replaced and everything else preserved. `List.copyOf` inside the constructor rejects a null list or null element with `NullPointerException`, but duplicate region ids, blank names and malformed bounds are only detected by `Site.validate()` when the enclosing manifest is validated. Capture planning expands regions, so this method is used when a project's selected area changes.

---

## 28. `trackedHashesForComparison()`

```java
public Map<String, String> trackedHashesForComparison()
```

Returns `trackedHashes` if it is non-empty, otherwise `fullHashes`. The fallback exists because `lvc.json` stores no hash maps: sites decoded from it start with empty maps and are hydrated separately, and older repositories may never have tracked hashes. Merge (`LvcSemanticMergeEngine`), capture-scan and hash-index writing use this accessor so they compare the strongest available reference without special-casing empty maps. A constructed site always has a non-null `fullHashes`, so the result is never null.

---

## 29. `validate()` (Site)

```java
private void validate()
```

Private check driven by `LvcManifest.validate()`. It requires non-blank `id`, `name` and `dimension`, re-runs `normalizeHashIndexPath(hashIndex)` as a defensive re-check of the stored path, and iterates regions: each `Region.validate()` runs and each id must be new to a local `HashSet`, otherwise `Duplicate LVC region id in site <id>: <regionId>` is thrown. It then walks `fullHashes` and `trackedHashes`, parsing every key with `LvcChunkCoordinate.parse` (malformed keys surface as its `IllegalArgumentException`) and requiring each value to start with `LvcContentFormat.HASH_ALGORITHM + ":"`. Finally, a non-empty `trackedHashes` map must have exactly the same key set as `fullHashes`, otherwise `LVC tracked hashes must match full hash keys for site <id>` is thrown.

---

## 30. `Region` (record)

```java
public record Region(String id, String name, List<Integer> min, List<Integer> size)
```

Nested record describing an axis-aligned box in site-local block coordinates. `min` is the inclusive minimum corner and `size` the extent per axis, both exactly three integers; `LvcCapturePlanner` reads them to compute chunk coverage and bit masks. The compact constructor copies the vectors, and the semantic rules (non-blank id/name, negative `min` allowed, strictly positive `size`) live in `validate()` so decoding stays separate from validation.

---

## 31. `Region()` (constructor)

```java
public Region
```

Compact canonical constructor that copies both vectors with `List.copyOf(Objects.requireNonNull(...))`. A null list or null element throws `NullPointerException`; no length, sign or blank-string checks are performed here. Because the copied lists are unmodifiable, the implicit accessors cannot be used to mutate a shared region.

---

## 32. `validate()` (Region)

```java
private void validate()
```

Private check invoked from `Site.validate()`. It requires non-blank `id` and `name`, then calls `validateVector(min, "region min", false)` and `validateVector(size, "region size", true)`, so a minimum corner may be negative or zero while every size must be strictly positive. Each violation is an `IllegalArgumentException` carrying the labelled vector field. The method does not check that the box is non-empty beyond the positive-size rule, which is sufficient because sizes of at least one guarantee at least one block.

---

## 33. `normalizeHashIndexPath()`

```java
private static String normalizeHashIndexPath(String hashIndex)
```

Normalizes and confines the hash-index path. It rejects null/blank input through `requireNotBlank`, normalizes `.`/`..` segments with `Path.normalize()`, and rejects an absolute path, a path whose first element is `..`, or a path with no name elements with `LVC site hash_index must be a relative path inside the repository: <path>`. It then replaces `\` with `/` for stable repository-relative storage and requires the `LvcContentFormat.HASH_INDEX_EXTENSION` suffix, otherwise `LVC site hash_index must end with .lvcidx: <path>` is thrown. It is called from the canonical `Site` constructor — and therefore from its two convenience overloads — and again from `Site.validate()`, and `Path.of` may still throw `InvalidPathException` for characters the platform rejects.

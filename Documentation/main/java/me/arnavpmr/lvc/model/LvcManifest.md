# LvcManifest

> **Software Detailed Documentation:** [LvcManifest_SDD.md](./LvcManifest_SDD.md)  
> **Source File:** [LvcManifest.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/model/LvcManifest.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [LvcManifest (Constructor)](#lvcmanifest-constructor)
- [create](#create)
- [validate](#validate)
- [site](#site)
- [withSiteFullHashes](#withsitefullhashes)
- [withSiteHashRefs](#withsitehashrefs)
- [withSite](#withsite)
- [requireEquals](#requireequals)
- [requireNotNull](#requirenotnull)
- [requireNotBlank](#requirenotblank)
- [validateVector](#validatevector)
- [Content (record)](#content-record)
- [Content (Constructor)](#content-constructor)
- [defaultContent](#defaultcontent)
- [validate (Content)](#validate-content)
- [Site (record)](#site-record)
- [Site (Constructor)](#site-constructor)
- [Site (Constructor: 5 arguments)](#site-constructor-5-arguments)
- [Site (Constructor: 6 arguments)](#site-constructor-6-arguments)
- [withFullHashes](#withfullhashes)
- [withHashRefs](#withhashrefs)
- [withName](#withname)
- [withRegions](#withregions)
- [trackedHashesForComparison](#trackedhashesforcomparison)
- [validate (Site)](#validate-site)
- [Region (record)](#region-record)
- [Region (Constructor)](#region-constructor)
- [validate (Region)](#validate-region)
- [normalizeHashIndexPath](#normalizehashindexpath)
- [See Also](#see-also)


## Usage

`LvcManifest` is the root metadata record of an LVC repository. It pins the manifest format tag, the project name, an internal content descriptor and the ordered list of sites, where each site carries its regions and one hash reference per tracked chunk. `LvcSemanticRepository` and `LvcManifestJsonCodec` construct it from `lvc.json`, capture and merge code derive updated copies through the `with*` methods, and every consumer reads it through the record accessors (`format()`, `name()`, `content()`, `sites()`). The canonical constructor does not validate, so a manifest produced with `new LvcManifest(...)` is only trustworthy after `validate()`; `create(...)` is the convenient validating factory.

---

## Decomposition Diagram

Function-level call decomposition for `LvcManifest.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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

## Fields

- `FORMAT` (`String`)  -  Manifest format tag, exactly `"lvc-manifest-v1"`. Every validated manifest must carry it.
- `CHUNK_FORMAT` (`String`)  -  Alias of `LvcContentFormat.CHUNK_FORMAT`, exactly `"lvcchunk-raw-v1"`; the chunk object format recorded in the content block.
- `format` (`String`)  -  Record component holding the manifest format tag; compared with `FORMAT` during validation.
- `name` (`String`)  -  Record component holding the project display name; must be non-blank once validated.
- `content` (`Content`)  -  Record component holding the content descriptor. The constructor always replaces the supplied value with `Content.defaultContent()`, so a decoded or caller-provided content block never survives.
- `sites` (`List<Site>`)  -  Record component holding the site list. Always an unmodifiable `List.copyOf` copy; order is preserved and site ids must be unique once validated.

---

## LvcManifest (Constructor)

### Signature
```java
public LvcManifest
```

### Description
Compact canonical constructor. It overwrites `content` with `Content.defaultContent()` and stores an unmodifiable copy of `sites`, rejecting a null list with `NullPointerException`. It performs no format, name or site validation, so callers that need a guaranteed-valid manifest must call `validate()` (or use `create`).

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `format` | `String` | Manifest format tag; must equal `FORMAT` for `validate()` to succeed. |
| `name` | `String` | Project display name; must be non-blank for `validate()` to succeed. |
| `content` | `Content` | Ignored: the constructor substitutes `Content.defaultContent()`. |
| `sites` | `List<Site>` | Sites to copy; non-null, and their ids must be unique once validated. |

### Returns
`LvcManifest` instance.

---

## create

### Signature
```java
public static LvcManifest create(String name, List<Site> sites)
```

### Description
Validating factory used when a project is created. It supplies `FORMAT`, `Content.defaultContent()` and the given sites, then delegates to `validate()`, so a blank name, a null site list or a duplicate site id fails immediately with `IllegalArgumentException` instead of surfacing later.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `name` | `String` | Project name; must be non-blank. |
| `sites` | `List<Site>` | Initial sites; non-null, individually valid and with unique ids. |

### Returns
A validated `LvcManifest` carrying `FORMAT` and the default content block.

---

## validate

### Signature
```java
public LvcManifest validate()
```

### Description
Enforces every manifest invariant and returns `this`, so it can be chained onto a constructor call. It requires `format` to equal `FORMAT`, a non-blank `name`, a non-null `content` whose own `validate()` passes, and a non-null `sites` list; then it validates each site and rejects duplicate site ids. Violations throw `IllegalArgumentException`; the manifest itself is never modified.

### Parameters
None.

### Returns
`this` manifest, after the checks pass.

---

## site

### Signature
```java
public Site site(String siteId)
```

### Description
Looks up a site by id with a linear scan over `sites`. The first site whose `id()` equals `siteId` is returned; if none matches it throws `IllegalArgumentException` with the message `Unknown LVC site id: <siteId>`. A null id simply matches nothing and therefore fails the same way.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `siteId` | `String` | Id of the site to return; no trimming or normalization is applied. |

### Returns
The matching `Site`, never `null` when the method returns normally.

---

## withSiteFullHashes

### Signature
```java
public LvcManifest withSiteFullHashes(String siteId, Map<String, String> fullHashes)
```

### Description
Convenience overload for callers that do not distinguish full and tracked hashes. It forwards the same map as both `fullHashes` and `trackedHashes` to `withSiteHashRefs`, so the resulting site passes the key-set equality check in `Site.validate()`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `siteId` | `String` | Id of the site to update; must exist in `sites`. |
| `fullHashes` | `Map<String, String>` | Chunk-key to object-id map used for both hash maps. |

### Returns
A new, validated manifest with the site's hash references replaced.

---

## withSiteHashRefs

### Signature
```java
public LvcManifest withSiteHashRefs(String siteId, Map<String, String> fullHashes, Map<String, String> trackedHashes)
```

### Description
Returns a new manifest in which the matching site is replaced by `site.withHashRefs(fullHashes, trackedHashes)`; every other site and the original order are preserved. The rebuilt manifest is passed through `validate()`, so an unknown id (`IllegalArgumentException`), a malformed chunk key or mismatched tracked/full key sets fail at this call. This is the method capture paths use to attach freshly captured hash maps to a site.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `siteId` | `String` | Id of the site to update; must exist in `sites`. |
| `fullHashes` | `Map<String, String>` | Chunk-key to full-object-id map; copied into a sorted unmodifiable map. |
| `trackedHashes` | `Map<String, String>` | Chunk-key to tracked-object-id map; either empty or with the same key set as `fullHashes`. |

### Returns
A new, validated manifest with the site's hash references replaced.

---

## withSite

### Signature
```java
public LvcManifest withSite(String siteId, Site updatedSite)
```

### Description
Replaces an existing site wholesale with a caller-built `Site`. It requires a non-blank `siteId`, a non-null `updatedSite` and an `updatedSite.id()` equal to `siteId`; each failure and an unknown id throw `IllegalArgumentException`. The rebuilt manifest is validated, so the replacement's regions, duplicate ids and hash references are re-checked.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `siteId` | `String` | Id of the site to replace; must be non-blank and present in `sites`. |
| `updatedSite` | `Site` | Replacement site; its own id must equal `siteId`. |

### Returns
A new, validated manifest containing `updatedSite` in place of the old site.

---

## requireEquals

### Signature
```java
private static void requireEquals(String expected, String actual, String label)
```

### Description
Private comparison guard used by the content and format checks. A mismatch under `Objects.equals` throws `IllegalArgumentException` with the message `Invalid LVC <label>: <actual>`; a null `actual` is rendered as `null` in the message.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `expected` | `String` | Required value, normally a format constant. |
| `actual` | `String` | Value read from the manifest being checked. |
| `label` | `String` | Field description inserted into the exception message. |

### Returns
`void`

---

## requireNotNull

### Signature
```java
private static <T> T requireNotNull(T value, String label)
```

### Description
Private null guard that throws `IllegalArgumentException` with the message `LVC <label> must not be null` and otherwise returns the value unchanged. The generic return type lets callers validate and continue in one expression, as in `requireNotNull(content, "content").validate()`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `value` | `T` | Value to check; may be null. |
| `label` | `String` | Field description inserted into the exception message. |

### Returns
The same `value`, now known to be non-null.

---

## requireNotBlank

### Signature
```java
private static void requireNotBlank(String value, String label)
```

### Description
Private guard rejecting null or blank values (`String.isBlank`) with `IllegalArgumentException` and the message `LVC <label> must not be blank`. It is used for the project name, site id/name/dimension, region id/name and the stored hash-index path.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `value` | `String` | Text to check; may be null. |
| `label` | `String` | Field description inserted into the exception message. |

### Returns
`void`

---

## validateVector

### Signature
```java
private static void validateVector(List<Integer> vector, String label, boolean positive)
```

### Description
Private guard for three-element coordinate vectors such as region bounds and chunk sizes. A null vector or one whose size is not 3 is rejected, then every element is checked for null; when `positive` is `true` values `<= 0` are also rejected, while `false` permits negative and zero coordinates so region minimums can sit below the origin. All failures throw `IllegalArgumentException`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `vector` | `List<Integer>` | Vector to check; must hold exactly three integers. |
| `label` | `String` | Field description inserted into the exception message. |
| `positive` | `boolean` | When `true`, every coordinate must be strictly positive. |

### Returns
`void`

---

## Content (record)

### Signature
```java
public record Content(
        @SerializedName("chunk_format") String chunkFormat,
        @SerializedName("hash_index_format") String hashIndexFormat,
        String hash,
        @SerializedName("chunk_size") List<Integer> chunkSize)
```

### Description
Nested record describing the repository's content format. In the current format it is internal metadata only: the `LvcManifest` constructor always installs `defaultContent()` and `LvcManifestJsonCodec` neither writes nor reads the block, so the `@SerializedName` annotations only document field names used by older manifests. The compact constructor copies `chunkSize`; format validation lives in the private `validate()`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `chunkFormat` | `String` | Chunk object format tag; must equal `LvcContentFormat.CHUNK_FORMAT`. |
| `hashIndexFormat` | `String` | Hash-index format tag; must equal `LvcContentFormat.HASH_INDEX_FORMAT`. |
| `hash` | `String` | Hash algorithm/digest name; must equal `LvcContentFormat.HASH_ALGORITHM`. |
| `chunkSize` | `List<Integer>` | Chunk extent as three positive integers; copied, defaulting to 16 per axis. |

### Returns
`Content` instance.

---

## Content (Constructor)

### Signature
```java
public Content
```

### Description
Compact canonical constructor. It replaces `chunkSize` with `List.copyOf(...)`, which yields an unmodifiable list and throws `NullPointerException` for a null list or a null element. No format checks run here; `Content.validate()` performs them when the enclosing manifest is validated.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `chunkFormat` | `String` | Chunk object format tag. |
| `hashIndexFormat` | `String` | Hash-index format tag. |
| `hash` | `String` | Hash algorithm/digest name. |
| `chunkSize` | `List<Integer>` | Chunk extent per axis; copied, never null afterwards. |

### Returns
`Content` instance.

---

## defaultContent

### Signature
```java
public static Content defaultContent()
```

### Description
Returns the single content block the codebase produces: `LvcContentFormat.CHUNK_FORMAT`, `LvcContentFormat.HASH_INDEX_FORMAT`, `LvcContentFormat.HASH_ALGORITHM` and a three-entry size list built from `LvcChunk.DEFAULT_SIZE`. `LvcManifest`'s constructor calls this unconditionally, and `LvcManifestJsonCodec.decode` passes its result explicitly.

### Parameters
None.

### Returns
A new `Content` with the default format tags and a `16,16,16` chunk size.

---

## validate (Content)

### Signature
```java
private void validate()
```

### Description
Private check invoked only from `LvcManifest.validate()`. It requires `chunkFormat`, `hashIndexFormat` and `hash` to equal the corresponding `LvcContentFormat` constants and verifies that `chunkSize` holds three strictly positive integers; every failure throws `IllegalArgumentException`. Because the enclosing constructor always installs default content, this check only fires for content values introduced some other way.

### Parameters
None.

### Returns
`void`

---

## Site (record)

### Signature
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

### Description
Nested record for one captured site: its identity (`id`, `name`), the dimension it lives in, its regions, the repository-relative hash-index path and one hash reference per tracked chunk. The compact constructor normalizes `hashIndex` and defensively copies all collections, so instances are immutable; full validation (ids, regions, chunk keys, hash prefixes and key-set equality) happens in `validate()`. `trackedHashes` is empty for sites decoded from `lvc.json`, because that file carries no hash maps until the hash index is hydrated.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `id` | `String` | Site id; non-blank and unique within the manifest, also used to derive the default index path. |
| `name` | `String` | Display name; must be non-blank once validated. |
| `dimension` | `String` | Dimension id such as `minecraft:overworld`; non-blank. |
| `regions` | `List<Region>` | Regions belonging to the site; copied, ids must be unique once validated. |
| `hashIndex` | `String` | Repository-relative `.lvcidx` path; null means `indexes/<id>.lvcidx`. |
| `fullHashes` | `Map<String, String>` | Chunk-key to full-object-id map; copied into a sorted unmodifiable map. |
| `trackedHashes` | `Map<String, String>` | Chunk-key to tracked-object-id map; null becomes an empty map, otherwise copied and sorted. |

### Returns
`Site` instance.

---

## Site (Constructor)

### Signature
```java
public Site
```

### Description
Compact canonical constructor. A null `hashIndex` is replaced by `LvcContentFormat.defaultHashIndexPath(id)` and the stored value is normalized to a repository-relative `.lvcidx` path; `regions` is copied with `List.copyOf`; both hash maps are copied into unmodifiable `TreeMap`s (sorted by chunk key), with `trackedHashes` defaulting to `Map.of()`. Null `regions`/`fullHashes` throw `NullPointerException`, while an unsafe id or an invalid `hashIndex` throws `IllegalArgumentException`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `id` | `String` | Site id; must be usable in an index file name when `hashIndex` is null. |
| `name` | `String` | Display name. |
| `dimension` | `String` | Dimension id. |
| `regions` | `List<Region>` | Regions to copy; non-null. |
| `hashIndex` | `String` | Explicit index path, or null to derive `indexes/<id>.lvcidx`. |
| `fullHashes` | `Map<String, String>` | Full hash references; non-null. |
| `trackedHashes` | `Map<String, String>` | Tracked hash references, or null for an empty map. |

### Returns
`Site` instance.

---

## Site (Constructor: 5 arguments)

### Signature
```java
public Site(String id, String name, String dimension, List<Region> regions, Map<String, String> fullHashes)
```

### Description
Convenience constructor for callers that have only full hashes. It derives `hashIndex` from the id and mirrors `fullHashes` into `trackedHashes`, matching the equality rule enforced by `validate()`. Project creation and integration fixtures use this form.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `id` | `String` | Site id; also determines the default index path. |
| `name` | `String` | Display name. |
| `dimension` | `String` | Dimension id. |
| `regions` | `List<Region>` | Regions to copy; non-null. |
| `fullHashes` | `Map<String, String>` | Hash references used for both full and tracked maps. |

### Returns
`Site` instance.

---

## Site (Constructor: 6 arguments)

### Signature
```java
public Site(String id, String name, String dimension, List<Region> regions, String hashIndex, Map<String, String> fullHashes)
```

### Description
Convenience constructor that accepts an explicit `hashIndex` while still mirroring `fullHashes` into `trackedHashes`. The path is normalized exactly as in the canonical constructor, so an absolute path, a `..` prefix or a missing `.lvcidx` extension throws `IllegalArgumentException`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `id` | `String` | Site id. |
| `name` | `String` | Display name. |
| `dimension` | `String` | Dimension id. |
| `regions` | `List<Region>` | Regions to copy; non-null. |
| `hashIndex` | `String` | Repository-relative `.lvcidx` path to normalize. |
| `fullHashes` | `Map<String, String>` | Hash references used for both full and tracked maps. |

### Returns
`Site` instance.

---

## withFullHashes

### Signature
```java
public Site withFullHashes(Map<String, String> fullHashes)
```

### Description
Returns a copy whose full and tracked hash maps are both set to `fullHashes`. It is a thin delegate to `withHashRefs(fullHashes, fullHashes)` and keeps id, name, dimension, regions and `hashIndex` unchanged.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `fullHashes` | `Map<String, String>` | Hash references to use for both maps. |

### Returns
A new `Site` with the given hash references.

---

## withHashRefs

### Signature
```java
public Site withHashRefs(Map<String, String> fullHashes, Map<String, String> trackedHashes)
```

### Description
Returns a copy with both hash maps replaced while all other components are carried over from `this`. The copy goes through the canonical constructor, so the maps are re-sorted and made unmodifiable; it does not validate, so key-set mismatch or malformed chunk keys surface only when the enclosing manifest is validated. Repository code calls this after reading a site's hash index.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `fullHashes` | `Map<String, String>` | New full hash references; non-null. |
| `trackedHashes` | `Map<String, String>` | New tracked hash references; null for an empty map. |

### Returns
A new `Site` with the supplied hash references.

---

## withName

### Signature
```java
public Site withName(String name)
```

### Description
Returns a copy with a new display name while every other component is preserved. The name is not checked here, so a blank value is accepted by the constructor and only rejected by the enclosing manifest's `validate()`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `name` | `String` | New display name; must be non-blank to survive validation. |

### Returns
A new `Site` carrying `name`.

---

## withRegions

### Signature
```java
public Site withRegions(List<Region> regions)
```

### Description
Returns a copy with a new region list. `List.copyOf` rejects a null list or null elements with `NullPointerException`, but region ids, bounds and sizes are only checked when the enclosing manifest is validated.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `regions` | `List<Region>` | New regions; non-null. |

### Returns
A new `Site` carrying `regions`.

---

## trackedHashesForComparison

### Signature
```java
public Map<String, String> trackedHashesForComparison()
```

### Description
Returns `trackedHashes` when it is non-empty and falls back to `fullHashes` otherwise. The fallback keeps older manifests usable: `lvc.json` stores no hash maps, and sites decoded from it have empty tracked hashes, so comparisons in merge, capture-scan and hash-index code transparently use the full hashes instead.

### Parameters
None.

### Returns
The map to use for tracked-content comparisons; never null for a constructed site.

---

## validate (Site)

### Signature
```java
private void validate()
```

### Description
Private check invoked from `LvcManifest.validate()`. It requires non-blank id, name and dimension, re-runs `normalizeHashIndexPath` on the stored path, validates each region and rejects duplicate region ids, parses every hash-map key with `LvcChunkCoordinate.parse`, requires each hash value to start with `"sha256:"`, and finally requires the `trackedHashes` key set to equal the `fullHashes` key set when tracked hashes are present. Failures throw `IllegalArgumentException` naming the site or chunk key.

### Parameters
None.

### Returns
`void`

---

## Region (record)

### Signature
```java
public record Region(String id, String name, List<Integer> min, List<Integer> size)
```

### Description
Nested record for a box-shaped region inside a site, expressed in site-local block coordinates: `min` is the inclusive minimum corner and `size` is the extent along each axis. Both lists are copied at construction; the region's content rules (non-blank id/name, three-coordinate vectors, positive sizes) are enforced by the private `validate()`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `id` | `String` | Region id; unique within its site. |
| `name` | `String` | Display name. |
| `min` | `List<Integer>` | Inclusive minimum corner as three integers; negatives allowed. |
| `size` | `List<Integer>` | Extent per axis as three strictly positive integers. |

### Returns
`Region` instance.

---

## Region (Constructor)

### Signature
```java
public Region
```

### Description
Compact canonical constructor that copies `min` and `size` with `List.copyOf`, throwing `NullPointerException` for a null list or null element. It validates nothing else, so malformed vectors and blank ids are accepted until the enclosing manifest is validated.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `id` | `String` | Region id. |
| `name` | `String` | Display name. |
| `min` | `List<Integer>` | Minimum corner; copied. |
| `size` | `List<Integer>` | Extent per axis; copied. |

### Returns
`Region` instance.

---

## validate (Region)

### Signature
```java
private void validate()
```

### Description
Private check called from `Site.validate()`. It requires non-blank `id` and `name`, a three-coordinate `min` whose values may be negative or zero, and a three-coordinate `size` whose values must all be strictly positive. Every violation throws `IllegalArgumentException` labelled with the region vector kind.

### Parameters
None.

### Returns
`void`

---

## normalizeHashIndexPath

### Signature
```java
private static String normalizeHashIndexPath(String hashIndex)
```

### Description
Normalizes and confines a site's hash-index path. It rejects a blank path, normalizes `.` and `..` segments, rejects absolute paths and paths whose first element is `..`, converts Windows `\` separators to `/`, and requires the `LvcContentFormat.HASH_INDEX_EXTENSION` (`.lvcidx`) suffix. The returned string is the repository-relative path stored on `Site` and later resolved against the repository root.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `hashIndex` | `String` | Candidate path from a manifest or constructor; non-null and non-blank. |

### Returns
The normalized repository-relative path with `/` separators and a `.lvcidx` suffix.

---

## See Also

- **Software Detailed Design:** [LvcManifest_SDD.md](./LvcManifest_SDD.md)

# VerifierInventoryOverlay

> **Software Detailed Documentation:** [VerifierInventoryOverlay_SDD.md](./VerifierInventoryOverlay_SDD.md)  
> **Source File:** [VerifierInventoryOverlay.java](../../../../../../../../../../src/main/java/me/arnavpmr/lvc/integration/litematica/verifier/VerifierInventoryOverlay.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [VerifierInventoryOverlay (Constructor)](#verifierinventoryoverlay-constructor)
- [onContainerClick](#oncontainerclick)
- [onScreenChanged](#onscreenchanged)
- [markOpenContainerChanged](#markopencontainerchanged)
- [drawScreenStack](#drawscreenstack)
- [finalizeDrawStack](#finalizedrawstack)
- [setSlotToExpectedItem](#setslottoexpecteditem)
- [renderPreviewTooltip (GuiContext, VerifierInventoryPreview, int, int)](#renderpreviewtooltip-guicontext-verifierinventorypreview-int-int)
- [renderPreviewTooltip (GuiContext, VerifierInventoryPreview, int, int, String, String)](#renderpreviewtooltip-guicontext-verifierinventorypreview-int-int-string-string)
- [drawStackInternal](#drawstackinternal)
- [finalizeDrawStackInternal](#finalizedrawstackinternal)
- [bindOpenContainer](#bindopencontainer)
- [containerMatchesExpectedInventory](#containermatchesexpectedinventory)
- [screenMatchesClickedBlock](#screenmatchesclickedblock)
- [createOpenContainerPreview](#createopencontainerpreview)
- [isBoundSlot](#isboundslot)
- [isCandidateContainerSlot](#iscandidatecontainerslot)
- [refreshOpenContainerPreviewIfChanged](#refreshopencontainerpreviewifchanged)
- [inventorySignature](#inventorysignature)
- [renderSide](#renderside)
- [SideMetrics (record)](#sidemetrics-record)
- [of](#of)
- [See Also](#see-also)


## Usage

`VerifierInventoryOverlay` renders the slot-level inventory differences of Litematica's schematic verifier: it colors mismatched slots in a real container screen and draws side-by-side expected/found inventory previews in tooltips. The static entry points are called from inventory mixins (`onContainerClick` from `MultiPlayerGameMode.useItemOn`, `onScreenChanged` from `Gui.setScreen`, `drawScreenStack` from `AbstractContainerScreen.extractSlot`, `markOpenContainerChanged` from container packet handlers), while short-lived instances are constructed around a single draw. Open-screen binding is a one-container-at-a-time global: a container click must be recorded and then the matching container screen opened on the client thread before the static draw hooks can do anything, and `Minecraft.getInstance().level` must be available when the screen changes. `renderPreviewTooltip` is also called directly by the change viewer, with custom before/after label keys.

---

## Decomposition Diagram

Function-level call decomposition for `VerifierInventoryOverlay.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/integration/litematica/verifier/VerifierInventoryOverlay.java
skinparam packageStyle rectangle

rectangle "VerifierInventoryOverlay.java" <<FileLevel>> as file_VerifierInventoryOverlay {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_VerifierInventoryOverlay {
    component "VerifierInventoryOverlay.java::<b>SideMetrics()</b>" <<FunctionLevel>> as m_1
    component "VerifierInventoryOverlay.java::<b>VerifierInventoryOverlay()</b>" <<FunctionLevel>> as m_2
    component "VerifierInventoryOverlay.java::<b>bindOpenContainer()</b>" <<FunctionLevel>> as m_3
    component "VerifierInventoryOverlay.java::<b>containerMatchesExpectedInventory()</b>" <<FunctionLevel>> as m_4
    component "VerifierInventoryOverlay.java::<b>createOpenContainerPreview()</b>" <<FunctionLevel>> as m_5
    component "VerifierInventoryOverlay.java::<b>drawScreenStack()</b>" <<FunctionLevel>> as m_6
    component "VerifierInventoryOverlay.java::<b>drawStackInternal()</b>" <<FunctionLevel>> as m_7
    component "VerifierInventoryOverlay.java::<b>finalizeDrawStack()</b>" <<FunctionLevel>> as m_8
    component "VerifierInventoryOverlay.java::<b>finalizeDrawStackInternal()</b>" <<FunctionLevel>> as m_9
    component "VerifierInventoryOverlay.java::<b>inventorySignature()</b>" <<FunctionLevel>> as m_10
    component "VerifierInventoryOverlay.java::<b>isBoundSlot()</b>" <<FunctionLevel>> as m_11
    component "VerifierInventoryOverlay.java::<b>isCandidateContainerSlot()</b>" <<FunctionLevel>> as m_12
    component "VerifierInventoryOverlay.java::<b>markOpenContainerChanged()</b>" <<FunctionLevel>> as m_13
    component "VerifierInventoryOverlay.java::<b>of()</b>" <<FunctionLevel>> as m_14
    component "VerifierInventoryOverlay.java::<b>onContainerClick()</b>" <<FunctionLevel>> as m_15
    component "VerifierInventoryOverlay.java::<b>onScreenChanged()</b>" <<FunctionLevel>> as m_16
    component "VerifierInventoryOverlay.java::<b>refreshOpenContainerPreviewIfChanged()</b>" <<FunctionLevel>> as m_17
    component "VerifierInventoryOverlay.java::<b>renderPreviewTooltip()</b>" <<FunctionLevel>> as m_18
    component "VerifierInventoryOverlay.java::<b>renderSide()</b>" <<FunctionLevel>> as m_19
    component "VerifierInventoryOverlay.java::<b>screenMatchesClickedBlock()</b>" <<FunctionLevel>> as m_20
    component "VerifierInventoryOverlay.java::<b>setSlotToExpectedItem()</b>" <<FunctionLevel>> as m_21
  }
}

cloud "VerifierInventoryPreview()" as ext_7
cloud "disabledSlots()" as ext_15
cloud "expected()" as ext_11
cloud "expectedStack()" as ext_10
cloud "found()" as ext_12
cloud "getInstance()" as ext_2
cloud "getOverlayColor()" as ext_9
cloud "getSchematicInventory()" as ext_3
cloud "height()" as ext_13
cloud "inventory()" as ext_4
cloud "ofBlockEntity()" as ext_5
cloud "ofContainer()" as ext_6
cloud "properties()" as ext_1
cloud "slotDiff()" as ext_8
cloud "type()" as ext_14

m_1 <--> m_14
m_1 <--> m_1
m_1 --> ext_1
m_3 <--> m_12
m_3 --> ext_2
m_3 --> ext_3
m_3 <--> m_20
m_3 <--> m_4
m_3 <--> m_5
m_3 <--> m_10
m_4 --> ext_4
m_5 --> ext_2
m_5 --> ext_5
m_5 --> ext_6
m_5 --> ext_7
m_6 --> m_17
m_6 <--> m_11
m_6 --> m_2
m_6 <--> m_7
m_7 --> ext_8
m_7 --> ext_9
m_7 --> ext_10
m_11 <--> m_12
m_13 <--> m_5
m_13 <--> m_10
m_14 <--> m_1
m_14 --> ext_1
m_16 --> m_3
m_17 <--> m_10
m_17 <--> m_5
m_18 --> ext_11
m_18 --> ext_12
m_18 <--> m_14
m_18 --> ext_13
m_18 --> m_19
m_19 --> ext_4
m_19 --> ext_14
m_19 --> ext_15
m_19 <--> m_14
m_19 --> m_2
m_21 <--> m_11
m_21 --> ext_8
m_21 --> ext_10
@enduml
```

PlantUML sources: [light theme](VerifierInventoryOverlay_decomposition_light.puml) · [dark theme](VerifierInventoryOverlay_decomposition_dark.puml)

---

## Fields

- `MISSING_ITEM_ALPHA` (`float`)  -  Constant alpha factor `0.5F` applied by the item-rendering mixins to the "ghost" expected stack that `drawStackInternal` substitutes for a missing item.
- `infoOverlayInstance` (`VerifierInventoryOverlay`, `@Nullable`)  -  Non-null only while `renderSide` is inside `InventoryOverlay.renderInventoryStacks`; the inventory-overlay mixin routes each stack back through this instance's `drawStackInternal`, and `MixinInventoryOverlayVerifierEmptySlots` uses null-ness to leave overlay slots empty.
- `hoveredStackToRender` (`ItemStack`, `@Nullable`, static)  -  Holds the stack whose malilib tooltip was suppressed because `delayRenderingHoveredStack` was set; `renderPreviewTooltip` draws the queued tooltip itself and resets the field.
- `delayRenderingHoveredStack` (`boolean`, static)  -  When `true`, `InventoryOverlay.renderStackToolTipStyled` is wrapped off and the hovered stack is saved instead; set only around the `renderSide` calls in `renderPreviewTooltip`.
- `isRenderingTransparentItem` (`boolean`, static)  -  Set while a REMOVED slot is being drawn as its expected stack, telling the item-rendering mixins to alpha-blend that stack; reset by `finalizeDrawStack` and `finalizeDrawStackInternal`.
- `transparentItemStates` (`Set<GuiItemRenderState>`, static)  -  Identity-backed set (`new ReferenceOpenHashSet<>()`) that collects the GUI item render states created during transparent rendering so a later render stage can recolor them; cleared by `MixinGuiRendererVerifierInventory`. The field is not `final`.
- `lastClickedPos` (`BlockPos`, `@Nullable`, private static)  -  Immutable position of the last container click that consumed the interaction, waiting for the next `MenuAccess` screen to bind to; cleared when a non-container screen is shown.
- `boundContainer` (`Container`, `@Nullable`, private static)  -  Live client-side container of the open menu slot that was recognized as belonging to the clicked block; held by reference for identity comparisons, not copied.
- `boundPos` (`BlockPos`, `@Nullable`, private static)  -  Immutable world position of `boundContainer`'s block, used when rebuilding the preview.
- `boundExpected` (`VerifierInventorySide`, `@Nullable`, private static)  -  Schematic-side inventory resolved by `VerifierInventoryLookup.getSchematicInventory` for the clicked block; retained as the template for later preview rebuilds.
- `boundPreview` (`VerifierInventoryPreview`, `@Nullable`, private static)  -  Current diff snapshot for the bound container, rebuilt eagerly by `markOpenContainerChanged` and lazily by `refreshOpenContainerPreviewIfChanged`.
- `boundContainerSignature` (`int`, private static)  -  `inventorySignature(boundContainer)` value at the last preview build; a mismatch triggers a rebuild.
- `preview` (`VerifierInventoryPreview`, final)  -  Preview this instance draws; never null in practice because the constructor assigns it directly.
- `colorSlots` (`boolean`, final)  -  Whether this instance may tint slots and substitute expected stacks; `true` for open-container draws and the found side of a tooltip, `false` for the expected side.

---

## VerifierInventoryOverlay (Constructor)

### Signature
```java
public VerifierInventoryOverlay(VerifierInventoryPreview preview, boolean colorSlots)
```

### Description
Stores the preview and the coloring mode. No preview is computed here and no static binding state is touched, so instances can be created freely inside a render pass; `drawStackInternal` performs all work on demand.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `preview` | [`VerifierInventoryPreview`](./VerifierInventoryPreview.md) | Diff snapshot whose `slotDiff`/`expectedStack` drive the drawing; not null-checked. |
| `colorSlots` | `boolean` | `true` to tint diff slots and ghost missing items, `false` to draw the stack untouched. |

### Returns
`VerifierInventoryOverlay` instance.

---

## onContainerClick

### Signature
```java
public static void onContainerClick(BlockHitResult hitResult)
```

### Description
Remembers `hitResult.getBlockPos().immutable()` as `lastClickedPos`. The mixin calls it only when `useItemOn` returned an `InteractionResult` that consumes the action, so the position identifies the block whose container is about to open; the position is copied because hit results may carry a mutable `BlockPos`. Nothing is validated here — block state, placement membership, and container size are checked when the screen is bound.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `hitResult` | `BlockHitResult` | Result of the successful block interaction; its block position is stored immutably. |

### Returns
`void`

---

## onScreenChanged

### Signature
```java
public static void onScreenChanged(@Nullable Screen screen)
```

### Description
Resets all bound state (`boundContainer`, `boundPos`, `boundExpected`, `boundPreview`, `boundContainerSignature`). If a click is pending and the new screen is a `MenuAccess`, it consumes the position and calls `bindOpenContainer`; if the new screen is not a `MenuAccess` it also discards any pending click. The call happens at the head of `Gui.setScreen`, so the binding exists before the new screen's first render pass.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `screen` | `Screen` | The screen being installed; only `MenuAccess` screens can bind a container. May be `null` when the screen is closed. |

### Returns
`void`

---

## markOpenContainerChanged

### Signature
```java
public static void markOpenContainerChanged()
```

### Description
Called after the client applies a container slot or content packet. When a container is bound, it rebuilds `boundPreview` from the bound position, container, and expected side, then refreshes `boundContainerSignature`. This makes the new contents visible on the next frame even before `drawScreenStack` performs its own signature check.

### Parameters
None.

### Returns
`void`

---

## drawScreenStack

### Signature
```java
public static ItemStack drawScreenStack(GuiContext ctx, Slot slot, ItemStack stack)
```

### Description
Entry point for `AbstractContainerScreen.extractSlot`. It first refreshes the bound preview if the live inventory signature changed, then returns `stack` unchanged unless a container is bound and the slot belongs to that container. For a bound slot it delegates to `new VerifierInventoryOverlay(boundPreview, true).drawStackInternal(...)`, so screen slots are always colored regardless of any instance state.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `ctx` | `GuiContext` | GUI context used for the slot overlay rectangle. |
| `slot` | `Slot` | Screen slot being extracted; its backing container is compared by identity with `boundContainer`. |
| `stack` | `ItemStack` | Stack the screen would draw; replaced only when a REMOVED slot has an expected stack. |

### Returns
`ItemStack`  -  the original stack, or a copy of the expected stack for a missing item that must render translucently.

---

## finalizeDrawStack

### Signature
```java
public static void finalizeDrawStack()
```

### Description
Resets the static `isRenderingTransparentItem` flag after `extractSlot` returns, so the transparency of a ghost item cannot leak into tooltips or later slot draws. Called from the same mixin injection that wraps `extractSlot`.

### Parameters
None.

### Returns
`void`

---

## setSlotToExpectedItem

### Signature
```java
public static boolean setSlotToExpectedItem(@Nullable Slot slot)
```

### Description
Temporarily writes an expected stack into a client slot so vanilla tooltip providers can see it. It requires a bound preview, a non-null bound slot, and `slotDiff(slot.getContainerSlot()) == REMOVED`; the expected stack must also be non-empty. On success it calls `slot.setByPlayer(expected.copy())` and returns `true`; the caller is responsible for restoring the previous stack after the tooltip is built.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `slot` | `Slot` | Hovered screen slot to hydrate; must belong to the bound container and be a REMOVED diff slot. May be `null`. |

### Returns
`boolean`  -  `true` if the slot was mutated, `false` if no preview is bound, the slot is not a bound REMOVED slot, or the expected stack is empty.

---

## renderPreviewTooltip (GuiContext, VerifierInventoryPreview, int, int)

### Signature
```java
public static void renderPreviewTooltip(GuiContext ctx, VerifierInventoryPreview preview, int mouseX, int mouseY)
```

### Description
Convenience overload that renders the tooltip with Litematica's own labels, passing `"litematica.gui.label.schematic_verifier.expected"` and `"litematica.gui.label.schematic_verifier.found"` to the six-argument overload.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `ctx` | `GuiContext` | GUI context to draw into. |
| `preview` | [`VerifierInventoryPreview`](./VerifierInventoryPreview.md) | Preview to display; may hold only one side. |
| `mouseX` | `int` | Mouse X in screen coordinates. |
| `mouseY` | `int` | Mouse Y in screen coordinates. |

### Returns
`void`

---

## renderPreviewTooltip (GuiContext, VerifierInventoryPreview, int, int, String, String)

### Signature
```java
public static void renderPreviewTooltip(GuiContext ctx, VerifierInventoryPreview preview, int mouseX, int mouseY,
                                            String expectedLabelKey, String foundLabelKey)
```

### Description
Draws a centered panel with the expected and found inventories side by side, each under a translated label. If one side is absent, the present side's `SideMetrics` is used for both columns, so the layout keeps two columns and the absent side renders as an empty generic inventory. The panel is centered horizontally (`max(2, (screenWidth - totalWidth) / 2)`) and placed above the screen middle (`max(2, screenHeight / 2 - totalHeight)`), using a gap of 8 and a label band of 14 pixels. `delayRenderingHoveredStack` suppresses malilib's per-stack tooltip during the two `renderSide` calls, after which the queued `hoveredStackToRender` is drawn once; the flag is reset by straight-line code, not a `finally` block.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `ctx` | `GuiContext` | GUI context to draw into. |
| `preview` | [`VerifierInventoryPreview`](./VerifierInventoryPreview.md) | Preview whose sides are rendered; both sides null makes the method return immediately. |
| `mouseX` | `int` | Mouse X used for stack hover detection and the final tooltip. |
| `mouseY` | `int` | Mouse Y used for stack hover detection and the final tooltip. |
| `expectedLabelKey` | `String` | Translation key for the left column label, resolved with `StringUtils.translate`. |
| `foundLabelKey` | `String` | Translation key for the right column label, resolved with `StringUtils.translate`. |

### Returns
`void`

---

## drawStackInternal

### Signature
```java
public ItemStack drawStackInternal(GuiContext ctx, Slot slot, ItemStack stack)
```

### Description
Draws one preview slot. When `colorSlots` is `false` or the diff is `MATCH`, the input stack is returned untouched. Otherwise a 16x16 rectangle at `slot.x`/`slot.y` is filled with `diff.getOverlayColor()`; for `REMOVED` slots with a non-empty expected stack, the method sets `isRenderingTransparentItem` and returns `expected.copy()` so the item is drawn as a translucent ghost. `ADDED` and `CHANGED` slots only get the tint. During preview rendering the slot is a synthetic `new Slot(null, index, x, y)`, so only the container index and coordinates are meaningful.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `ctx` | `GuiContext` | GUI context used for the overlay rectangle. |
| `slot` | `Slot` | Slot carrying the container index and draw coordinates. |
| `stack` | `ItemStack` | Original stack at that index. |

### Returns
`ItemStack`  -  `stack` unchanged, or the expected stack copy for a missing item.

---

## finalizeDrawStackInternal

### Signature
```java
public void finalizeDrawStackInternal()
```

### Description
Instance counterpart of `finalizeDrawStack`, called by the inventory-overlay mixin after each stack drawn through `infoOverlayInstance`. It resets the same static transparency flag; the instance itself is not otherwise modified.

### Parameters
None.

### Returns
`void`

---

## bindOpenContainer

### Signature
```java
private static void bindOpenContainer(Screen screen, BlockPos pos)
```

### Description
Validates the newly opened screen and binds it to the clicked schematic container. It takes the first menu slot whose backing container is not the player `Inventory` and not a `ResultContainer`, requires a client level, resolves the expected side through `VerifierInventoryLookup.getSchematicInventory(pos, state)`, and accepts the binding only if the screen shape matches the clicked block, the live container's size equals the expected inventory's size, and the expected side exists. On success it stores the live `validSlot.container`, an immutable position, the expected side, a freshly built preview, and the container signature. Any failed check returns silently, leaving no binding.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `screen` | `Screen` | New screen, already known to implement `MenuAccess`. |
| `pos` | `BlockPos` | Clicked block position whose container was opened. |

### Returns
`void`

---

## containerMatchesExpectedInventory

### Signature
```java
private static boolean containerMatchesExpectedInventory(Container container, VerifierInventorySide expected)
```

### Description
Compares only `container.getContainerSize()` with `expected.inventory().getContainerSize()`. Contents are deliberately not compared here — the slot diff itself provides that — so a same-sized but different container still binds, and the preview then reports every differing slot.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `container` | `Container` | Live container behind the opened menu slot. |
| `expected` | [`VerifierInventorySide`](./VerifierInventorySide.md) | Schematic-side inventory that the container is compared against. |

### Returns
`boolean`  -  `true` when both containers report the same slot count.

---

## screenMatchesClickedBlock

### Signature
```java
private static boolean screenMatchesClickedBlock(Screen screen, BlockState state)
```

### Description
Rejects a binding when the clicked block is a `ShulkerBoxBlock` but the open screen is not a `ShulkerBoxScreen`, so a shulker box is only bound when its own screen is open. Every other block type is accepted unconditionally, because the container size check in `bindOpenContainer` provides the remaining discrimination.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `screen` | `Screen` | Screen that was opened. |
| `state` | `BlockState` | State of the clicked block in the client level. |

### Returns
`boolean`  -  `false` for a shulker box opened through a non-shulker screen, `true` otherwise.

---

## createOpenContainerPreview

### Signature
```java
@Nullable
private static VerifierInventoryPreview createOpenContainerPreview(BlockPos pos, Container container, @Nullable VerifierInventorySide expected)
```

### Description
Builds the diff snapshot for the open container. The found side is built from the live container using, in order of preference, the expected side as template (it supplies the overlay type and disabled-slot metadata), the block entity at `pos` if it is a `Container`, or the best inventory type that `InventoryOverlay.getBestInventoryType(container, new CompoundData())` reports. The method is annotated `@Nullable` but no path returns `null`; the annotation documents the caller's defensive handling rather than a real outcome.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `pos` | `BlockPos` | Position of the opened container; passed into the preview. |
| `container` | `Container` | Live client-side inventory whose contents are classified. |
| `expected` | [`VerifierInventorySide`](./VerifierInventorySide.md) | Schematic side, or `null` when the block has no schematic inventory. |

### Returns
[`VerifierInventoryPreview`](./VerifierInventoryPreview.md)  -  a new preview comparing the expected side (possibly `null`) and the live container.

---

## isBoundSlot

### Signature
```java
private static boolean isBoundSlot(Slot slot)
```

### Description
Returns `true` only when the slot's backing container is the exact same object as `boundContainer` (`==`, not `equals`) and the slot passes `isCandidateContainerSlot`. This keeps the overlay from recoloring the player inventory, the crafting result, or slots of an unrelated menu.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `slot` | `Slot` | Slot to test. |

### Returns
`boolean`  -  `true` if the slot belongs to the bound container and is a candidate container slot.

---

## isCandidateContainerSlot

### Signature
```java
private static boolean isCandidateContainerSlot(Slot slot)
```

### Description
Excludes slots backed by the player's `Inventory` or by a `ResultContainer`; everything else counts as part of the opened block's container. It does not inspect the slot index or the block type, so it is combined with the identity check in `isBoundSlot` before any drawing happens.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `slot` | `Slot` | Slot whose backing container is classified. |

### Returns
`boolean`  -  `true` if the slot is not a player-inventory or result slot.

---

## refreshOpenContainerPreviewIfChanged

### Signature
```java
private static void refreshOpenContainerPreviewIfChanged()
```

### Description
Lightweight lazy refresh used on the draw path. When a container is bound, it recomputes `inventorySignature(boundContainer)` and, if the value differs from `boundContainerSignature`, rebuilds the preview and stores the new signature. It returns immediately when nothing is bound, so the unbound case is cheap on every slot extraction.

### Parameters
None.

### Returns
`void`

---

## inventorySignature

### Signature
```java
private static int inventorySignature(Container container)
```

### Description
Computes a structural hash of the container's size, each stack's item identity (`System.identityHashCode(stack.getItem())`), and each stack's count. Empty slots still execute two multiplier steps, mirroring the two additions used for a present stack. Item components, damage, and custom names are not part of the hash, so a change that only alters a stack's components with the same item and count will not trigger a preview rebuild; collisions between different layouts are possible because the result is a plain `int`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `container` | `Container` | Container to summarize. |

### Returns
`int`  -  hash of the container size and slot contents.

---

## renderSide

### Signature
```java
private static void renderSide(GuiContext ctx, VerifierInventoryPreview preview, @Nullable VerifierInventorySide side, SideMetrics metrics,
                                   boolean colorSlots, int x, int y, int mouseX, int mouseY)
```

### Description
Draws one inventory column of a preview. It selects the side's inventory, overlay type, and disabled slots, falling back to a `SimpleContainer(metrics.totalSlots())`, `InventoryOverlayType.GENERIC`, and an empty set when `side` is `null`; then it draws the background and stacks through malilib's `InventoryOverlay`. Around `renderInventoryStacks` it sets `infoOverlayInstance` to a temporary overlay so the inventory mixin can tint or replace every stack, and clears the field afterwards.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `ctx` | `GuiContext` | GUI context to draw into. |
| `preview` | [`VerifierInventoryPreview`](./VerifierInventoryPreview.md) | Preview passed to the temporary per-stack overlay. |
| `side` | [`VerifierInventorySide`](./VerifierInventorySide.md) | Inventory to draw, or `null` for an empty placeholder. |
| `metrics` | `SideMetrics` | Geometry (size, slot grid, offsets) for the column. |
| `colorSlots` | `boolean` | Whether the temporary overlay tints slots and substitutes missing items. |
| `x` | `int` | Left edge of the inventory background. |
| `y` | `int` | Top edge of the inventory background. |
| `mouseX` | `int` | Mouse X for hover handling inside the inventory. |
| `mouseY` | `int` | Mouse Y for hover handling inside the inventory. |

### Returns
`void`

---

## SideMetrics (record)

### Signature
```java
private record SideMetrics(int width, int height, int slotsPerRow, int slotOffsetX, int slotOffsetY, int totalSlots)
```

### Description
Immutable geometry carrier copied out of malilib's reusable `InventoryProperties`, so the tooltip layout never retains the shared temporary properties object. It is only produced by `of` and read by `renderPreviewTooltip`/`renderSide`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `width` | `int` | Background width in pixels. |
| `height` | `int` | Background height in pixels. |
| `slotsPerRow` | `int` | Number of slots drawn per row. |
| `slotOffsetX` | `int` | Horizontal offset from the background origin to the first slot. |
| `slotOffsetY` | `int` | Vertical offset from the background origin to the first slot. |
| `totalSlots` | `int` | Number of slots the background represents, including empty placeholder slots. |

### Returns
`SideMetrics` instance.

---

## of

### Signature
```java
private static SideMetrics of(@Nullable VerifierInventorySide side)
```

### Description
Reads `side.properties()` and copies its six geometry fields into a new record. For a `null` side it asks `InventoryOverlay.getInventoryPropsTemp(InventoryOverlayType.GENERIC, 0)` instead, yielding the empty generic geometry used for a missing column.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `side` | [`VerifierInventorySide`](./VerifierInventorySide.md) | Inventory side to measure, or `null`. |

### Returns
`SideMetrics`  -  geometry for the side, or generic zero-slot geometry when it is `null`.

---

## See Also

- **Software Detailed Design:** [VerifierInventoryOverlay_SDD.md](./VerifierInventoryOverlay_SDD.md)

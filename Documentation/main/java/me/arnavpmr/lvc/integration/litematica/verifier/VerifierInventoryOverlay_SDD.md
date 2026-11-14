# VerifierInventoryOverlay — Software Detailed Design

> **API Documentation:** [VerifierInventoryOverlay.md](./VerifierInventoryOverlay.md)  
> **Source File:** [VerifierInventoryOverlay.java](../../../../../../../../../../src/main/java/me/arnavpmr/lvc/integration/litematica/verifier/VerifierInventoryOverlay.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `onContainerClick()`](#6-oncontainerclick)
- [7. `onScreenChanged()`](#7-onscreenchanged)
- [8. `markOpenContainerChanged()`](#8-markopencontainerchanged)
- [9. `drawScreenStack()`](#9-drawscreenstack)
- [10. `finalizeDrawStack()`](#10-finalizedrawstack)
- [11. `setSlotToExpectedItem()`](#11-setslottoexpecteditem)
- [12. `renderPreviewTooltip()` (GuiContext, VerifierInventoryPreview, int, int)](#12-renderpreviewtooltip-guicontext-verifierinventorypreview-int-int)
- [13. `renderPreviewTooltip()` (GuiContext, VerifierInventoryPreview, int, int, String, String)](#13-renderpreviewtooltip-guicontext-verifierinventorypreview-int-int-string-string)
- [14. `drawStackInternal()`](#14-drawstackinternal)
- [15. `finalizeDrawStackInternal()`](#15-finalizedrawstackinternal)
- [16. `bindOpenContainer()`](#16-bindopencontainer)
- [17. `containerMatchesExpectedInventory()`](#17-containermatchesexpectedinventory)
- [18. `screenMatchesClickedBlock()`](#18-screenmatchesclickedblock)
- [19. `createOpenContainerPreview()`](#19-createopencontainerpreview)
- [20. `isBoundSlot()`](#20-isboundslot)
- [21. `isCandidateContainerSlot()`](#21-iscandidatecontainerslot)
- [22. `refreshOpenContainerPreviewIfChanged()`](#22-refreshopencontainerpreviewifchanged)
- [23. `inventorySignature()`](#23-inventorysignature)
- [24. `renderSide()`](#24-renderside)
- [25. `SideMetrics` (record)](#25-sidemetrics-record)
- [26. `of()` (SideMetrics)](#26-of-sidemetrics)


## Usage

The class sits entirely on the client rendering path: `MixinMultiPlayerGameModeInventory`, `MixinMinecraftGui`, `MixinClientPacketListenerInventory`, `MixinAbstractContainerScreenInventory`, and the `InventoryOverlay`/GUI-item mixins call its static hooks, while the change viewer calls `renderPreviewTooltip` directly. There is no task, tick, or JGit involvement and no lifecycle beyond the static open-container binding, which is rebuilt on each screen change. All methods run on the client thread during interaction, packet handling, or a GUI render pass; the static flags and `infoOverlayInstance` are reentrancy-sensitive because malilib's overlay draws stacks through the temporary instance. The only cross-frame state is `lastClickedPos`, the `bound*` binding, and the public rendering statics, all overwritten or reset by the next interaction or draw.

---

## 1. Overview

Litematica's verifier records an inventory mismatch as a `BlockMismatch` record with expected and found block states but no slot payload. Gitmatica wants more than a marker: it wants the opened chest's slots tinted per diff and a two-column expected/found preview in the change viewer. `VerifierInventoryOverlay` is the rendering half of that feature. It classifies slots through [`VerifierInventoryPreview`](./VerifierInventoryPreview.md), draws either a live `AbstractContainerScreen` slot or a malilib-rendered inventory, and exposes transient flags that the item-rendering mixins use to make a missing expected item look translucent.

There are two rendering modes with different state ownership. The open-container mode is static: `onContainerClick` parks a clicked position, `onScreenChanged` binds the first non-player container slot of the new menu to the clicked block after size and screen-shape validation, and every `extractSlot` call routes bound slots through `drawStackInternal`. The tooltip mode is instance-based: `renderPreviewTooltip` computes a centered layout, calls `renderSide` for each column, and lets `renderSide` install a temporary `infoOverlayInstance` so malilib's own stack loop reaches back into `drawStackInternal`. Invariants: only slots whose backing container is the exact bound container are touched; a preview is never cached across different inventory contents without a signature check; and the static flags that item rendering reads are cleared by `finalizeDrawStack`/`finalizeDrawStackInternal`.

Nested types:

- `SideMetrics`  -  private record `(int width, int height, int slotsPerRow, int slotOffsetX, int slotOffsetY, int totalSlots)` copying malilib's reusable inventory geometry; its only factory is `of(VerifierInventorySide)`.

---

## Decomposition Diagram

Function-level call decomposition for `VerifierInventoryOverlay.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.integration.litematica.verifier;
```

```java
import java.util.Set;
import javax.annotation.Nullable;
import it.unimi.dsi.fastutil.objects.ReferenceOpenHashSet;
import net.minecraft.client.Minecraft;
import net.minecraft.client.gui.screens.Screen;
import net.minecraft.client.gui.screens.inventory.MenuAccess;
import net.minecraft.client.gui.screens.inventory.ShulkerBoxScreen;
import net.minecraft.client.renderer.state.gui.GuiItemRenderState;
import net.minecraft.core.BlockPos;
import net.minecraft.world.Container;
import net.minecraft.world.SimpleContainer;
import net.minecraft.world.entity.player.Inventory;
import net.minecraft.world.inventory.ResultContainer;
import net.minecraft.world.inventory.Slot;
import net.minecraft.world.item.ItemStack;
import net.minecraft.world.level.block.ShulkerBoxBlock;
import net.minecraft.world.level.block.entity.BlockEntity;
import net.minecraft.world.level.block.state.BlockState;
import net.minecraft.world.phys.BlockHitResult;
import fi.dy.masa.litematica.render.RenderUtils;
import fi.dy.masa.malilib.gui.GuiBase;
import fi.dy.masa.malilib.render.GuiContext;
import fi.dy.masa.malilib.render.InventoryOverlay;
import fi.dy.masa.malilib.render.InventoryOverlay.InventoryProperties;
import fi.dy.masa.malilib.render.InventoryOverlayType;
import fi.dy.masa.malilib.util.GuiUtils;
import fi.dy.masa.malilib.util.StringUtils;
import fi.dy.masa.malilib.util.data.tag.CompoundData;
```

- `Set` and `ReferenceOpenHashSet`  -  the public identity-based `transparentItemStates` set filled by the GUI item-state mixin.
- `Nullable`  -  documents the bindings that are absent while no container is open, plus the nullable `expected` and `side` parameters.
- Minecraft client (`Minecraft`, `Screen`, `MenuAccess`, `ShulkerBoxScreen`, `GuiItemRenderState`)  -  level access, screen shape checks, menu slot enumeration, and the render-state objects collected during transparent rendering.
- World model (`BlockPos`, `BlockHitResult`, `Container`, `SimpleContainer`, `Inventory`, `ResultContainer`, `Slot`, `ItemStack`, `ShulkerBoxBlock`, `BlockEntity`, `BlockState`)  -  click coordinates, container identity and slot routing, ghost stack substitution, and the shulker-specific screen rule.
- Litematica `RenderUtils`  -  `renderBackgroundMask` for the tooltip panel shadow. Its malilib namesake is fully qualified at the `drawOutlinedBox` call site to avoid the import clash.
- malilib rendering (`GuiBase`, `GuiContext`, `InventoryOverlay`, `InventoryOverlay.InventoryProperties`, `InventoryOverlayType`, `GuiUtils`, `StringUtils`, `CompoundData`)  -  overlay background/stack rendering, geometry, panel colors and labels, screen size, translation, and the fallback inventory type.

---

## 3. Class Declaration

```java
public class VerifierInventoryOverlay
{
```

An ordinary public class with no base class or interface: it is a namespace for static hooks plus a two-field draw helper. It is not `final`, but no subclass exists and all call sites go through static entry points, so the modifier simply was not narrowed. Mixins call the static entry points by name, so the class is effectively a global singleton around the one open container.

---

## 4. Instance Fields

```java
public static final float MISSING_ITEM_ALPHA;
@Nullable public static VerifierInventoryOverlay infoOverlayInstance;
@Nullable public static ItemStack hoveredStackToRender;
public static boolean delayRenderingHoveredStack;
public static boolean isRenderingTransparentItem;
public static Set<GuiItemRenderState> transparentItemStates;
@Nullable private static BlockPos lastClickedPos;
@Nullable private static Container boundContainer;
@Nullable private static BlockPos boundPos;
@Nullable private static VerifierInventorySide boundExpected;
@Nullable private static VerifierInventoryPreview boundPreview;
private static int boundContainerSignature;
private final VerifierInventoryPreview preview;
private final boolean colorSlots;
```

| Field | Type | Description |
|-------|------|-------------|
| `MISSING_ITEM_ALPHA` | `float` | `0.5F`; alpha factor used by the GUI/render mixins for ghost expected items. |
| `infoOverlayInstance` | `VerifierInventoryOverlay` | Temporary per-stack router installed by `renderSide`; `null` outside `renderInventoryStacks`. |
| `hoveredStackToRender` | `ItemStack` | Deferred hovered stack captured while tooltip rendering is delayed; consumed once by `renderPreviewTooltip`. |
| `delayRenderingHoveredStack` | `boolean` | Suppresses malilib's stack tooltip during preview drawing. |
| `isRenderingTransparentItem` | `boolean` | Marks the current stack as a translucent expected item; reset after each slot. |
| `transparentItemStates` | `Set<GuiItemRenderState>` | Identity set of item states created while transparent; populated and cleared by the GUI render mixins. Not final. |
| `lastClickedPos` | `BlockPos` | Pending container click, immutable; consumed by `onScreenChanged`. |
| `boundContainer` | `Container` | Live menu container selected by `bindOpenContainer`; compared by reference. |
| `boundPos` | `BlockPos` | Immutable position of the bound block. |
| `boundExpected` | `VerifierInventorySide` | Schematic side used as the rebuild template. |
| `boundPreview` | `VerifierInventoryPreview` | Latest diff snapshot for the bound container. |
| `boundContainerSignature` | `int` | Signature at the last preview build. |
| `preview` | `VerifierInventoryPreview` | Per-instance preview being drawn. |
| `colorSlots` | `boolean` | Per-instance drawing mode; `false` renders the expected column plainly. |

---

## 5. Constructor

```java
public VerifierInventoryOverlay(VerifierInventoryPreview preview, boolean colorSlots)
```

Initialization is two assignments in declaration order: `preview` first, then `colorSlots`. Nothing is copied, validated, or registered, and no static state is read or written, so constructing an overlay inside a render loop has no side effects. The instance is only meaningful for `drawStackInternal`/`finalizeDrawStackInternal`; all other behavior is static.

---

## 6. `onContainerClick()`

```java
public static void onContainerClick(BlockHitResult hitResult)
```

The mixin calls this at `RETURN` of `MultiPlayerGameMode.useItemOn` only when the returned `InteractionResult.consumesAction()` is true, so the position belongs to an interaction that actually opened a menu. `BlockHitResult.getBlockPos()` may return a mutable position, so the method stores `immutable()`. It does not inspect the block, the hand, or the side of the hit; those decisions are deferred until the menu is visible, where the container size and the shulker screen rule can be checked.

---

## 7. `onScreenChanged()`

```java
public static void onScreenChanged(@Nullable Screen screen)
```

Runs at the head of `Gui.setScreen`, before the new screen is rendered, in three steps:

1. Clear `boundContainer`, `boundPos`, `boundExpected`, `boundPreview`, and reset `boundContainerSignature` to `0`; the previous menu is no longer the current one.
2. If the screen is not a `MenuAccess`, drop any pending click (`lastClickedPos = null`) and return. If it is a `MenuAccess` but no click is pending, return without changes.
3. Otherwise consume `lastClickedPos` (set it to `null`) and call `bindOpenContainer(screen, pos)`, which may still reject the binding.

The screen is only examined through `instanceof`, so a `null` screen (screen closed) safely resets the binding and drops the pending click.

---

## 8. `markOpenContainerChanged()`

```java
public static void markOpenContainerChanged()
```

Called from `ClientPacketListener` handlers at `RETURN`, after the slot or full-content packet has been applied to the menu. When a container is bound, it recomputes the preview from `boundPos`, `boundContainer`, and `boundExpected`, and stores the new `inventorySignature`. The method does not verify that the changed container is the bound one — the binding is to the currently open menu, and the packet handlers run for that menu.

---

## 9. `drawScreenStack()`

```java
public static ItemStack drawScreenStack(GuiContext ctx, Slot slot, ItemStack stack)
```

Invoked from the `extractSlot` expression replacement. The method refreshes the preview by signature on every call, returns the stack unchanged when no binding exists or `isBoundSlot(slot)` is false, and otherwise allocates a throwaway `new VerifierInventoryOverlay(boundPreview, true)` to call `drawStackInternal`. Creating an instance per slot is intentional: the screen path has no persistent overlay object and always colors slots. The returned stack may be the expected stack copy, which the screen then draws with `isRenderingTransparentItem` set; `finalizeDrawStack` clears that flag after the slot.

---

## 10. `finalizeDrawStack()`

```java
public static void finalizeDrawStack()
```

Injected at `RETURN` of `extractSlot`. It clears the static transparency flag so a ghost item drawn for one slot cannot affect later slot rendering, tooltip rendering, or GUI item extraction. It does not clear `transparentItemStates`, which belongs to the frame-level GUI renderer mixin.

---

## 11. `setSlotToExpectedItem()`

```java
public static boolean setSlotToExpectedItem(@Nullable Slot slot)
```

Used by the tooltip mixin to make a missing expected item visible to vanilla tooltip providers. The method rejects a `null` slot, an absent binding, a non-bound slot, any diff other than `REMOVED`, and an empty expected stack. On success it calls `slot.setByPlayer(expected.copy())` — a client-side mutation of the open menu — and returns `true`; the calling mixin captures the previous stack and writes it back after the tooltip has been extracted. A `false` result leaves the slot untouched.

---

## 12. `renderPreviewTooltip()` (GuiContext, VerifierInventoryPreview, int, int)

```java
public static void renderPreviewTooltip(GuiContext ctx, VerifierInventoryPreview preview, int mouseX, int mouseY)
```

Thin overload that forwards to the six-argument variant with Litematica's label keys `"litematica.gui.label.schematic_verifier.expected"` and `"litematica.gui.label.schematic_verifier.found"`. The split exists so the change viewer can substitute `"gitmatica.gui.label.lvc_change_viewer.before"` and `"gitmatica.gui.label.lvc_change_viewer.after"` without duplicating the layout code.

---

## 13. `renderPreviewTooltip()` (GuiContext, VerifierInventoryPreview, int, int, String, String)

```java
public static void renderPreviewTooltip(GuiContext ctx, VerifierInventoryPreview preview, int mouseX, int mouseY,
                                            String expectedLabelKey, String foundLabelKey)
```

The layout and draw order are:

1. Read `preview.expected()` and `preview.found()`; return when both are `null`.
2. Build `SideMetrics` for each side, substituting the other side's metrics when one is absent (`SideMetrics.of(expected != null ? expected : found)` and the mirror image).
3. Compute `totalWidth = expectedWidth + foundWidth + gap + 20` with `gap = 8`, and `totalHeight = max(height) + 14 + 12`; place the panel at `max(2, (screenWidth - totalWidth) / 2)` and `max(2, screenHeight / 2 - totalHeight)`, using `GuiUtils` for the screen size.
4. Draw the Litematica background mask and a malilib outlined box (`0xFF000000` fill, `GuiBase.COLOR_HORIZONTAL_BAR` border), then both labels in bold white at `y + 5`.
5. Set `delayRenderingHoveredStack = true`, render the expected column at `x + 8` with `colorSlots = false`, render the found column at `xExpected + expectedWidth + gap` with `colorSlots = true`, then reset the flag.
6. If the suppressed tooltip was captured in `hoveredStackToRender`, draw it once at the mouse with `InventoryOverlay.renderStackToolTipStyled` and clear the field.

The two `renderSide` calls are not wrapped in `try`/`finally`, so an exception escaping malilib would leave `delayRenderingHoveredStack` set for the rest of the frame. No preview should be `null`; the caller is responsible for that because the method dereferences it immediately.

---

## 14. `drawStackInternal()`

```java
public ItemStack drawStackInternal(GuiContext ctx, Slot slot, ItemStack stack)
```

The per-slot decision table is:

1. `colorSlots == false` returns `stack` untouched (the expected column is shown as-is).
2. `this.preview.slotDiff(slot.getContainerSlot())` returns `MATCH` → return `stack`.
3. Otherwise draw a 16x16 rectangle at `slot.x`, `slot.y` with the diff's overlay color (`0x80` alpha green/red/yellow).
4. `REMOVED` with a non-empty `expectedStack` → set `isRenderingTransparentItem`, return `expected.copy()`; the item renderer then alpha-blends it to `MISSING_ITEM_ALPHA`.
5. `ADDED`, `CHANGED`, or a `REMOVED` slot with no expected stack → return the original `stack` after the tint.

In the preview path the slot argument is a synthetic `new Slot(null, index, (int) x, (int) y)` created by the inventory mixin, so `slot.container` is `null` and only `getContainerSlot()`, `x`, and `y` are meaningful. The method never touches the real menu.

---

## 15. `finalizeDrawStackInternal()`

```java
public void finalizeDrawStackInternal()
```

Called by the inventory-overlay mixin after each `original.call` for a stack drawn through `infoOverlayInstance`. It resets the same static `isRenderingTransparentItem` flag as the screen path, ensuring a ghost item in one column does not make the next column transparent. The instance method is used instead of the static one purely because the mixin reaches the overlay through `infoOverlayInstance`.

---

## 16. `bindOpenContainer()`

```java
private static void bindOpenContainer(Screen screen, BlockPos pos)
```

Binding runs a fixed validation chain; any failure returns without binding:

1. Cast the screen to `MenuAccess` and scan `access.getMenu().slots` for the first slot whose container passes `isCandidateContainerSlot`; no such slot means there is nothing to compare.
2. Require `Minecraft.getInstance().level`; without a level neither the block state nor the schematic lookup can be evaluated.
3. Read the block state at `pos` and resolve the expected side with `VerifierInventoryLookup.getSchematicInventory(pos, state).orElse(null)`.
4. Require the expected side, `screenMatchesClickedBlock(screen, state)`, and `containerMatchesExpectedInventory(validSlot.container, expected)`.
5. Store the live `validSlot.container` by reference, `pos.immutable()`, the expected side, a new preview, and the container signature.

The slot scan deliberately ignores slot index and menu class; the size comparison plus the shulker screen rule are the only identity checks. The stored container is the live menu container, so later diffing always reads current contents.

---

## 17. `containerMatchesExpectedInventory()`

```java
private static boolean containerMatchesExpectedInventory(Container container, VerifierInventorySide expected)
```

A one-line size comparison between the live menu container and the expected schematic inventory. It is a coarse guard: any live container whose slot count matches the schematic inventory is accepted, regardless of block type, and only the shulker screen rule adds a type-specific check. Contents are intentionally excluded because `VerifierInventoryPreview` exists to report content differences. A `null` expected side is prevented by the caller's earlier check, but a `null` container would throw here.

---

## 18. `screenMatchesClickedBlock()`

```java
private static boolean screenMatchesClickedBlock(Screen screen, BlockState state)
```

Returns `false` only when the clicked state's block is a `ShulkerBoxBlock` and the screen is not a `ShulkerBoxScreen`; all other combinations return `true`. The special case ensures a shulker box is only bound when its own screen is open, so an unrelated menu that happens to expose a same-sized container cannot be colored as the shulker box. Because `state.getBlock() instanceof ShulkerBoxBlock` also matches the regular and trapped variants, both require `ShulkerBoxScreen`.

---

## 19. `createOpenContainerPreview()`

```java
@Nullable
private static VerifierInventoryPreview createOpenContainerPreview(BlockPos pos, Container container, @Nullable VerifierInventorySide expected)
```

The found side is constructed in a three-level fallback:

1. If a client level exists and `level.getBlockEntity(pos)` is a `Container`, build a template with `VerifierInventorySide.ofBlockEntity(blockEntity, level.registryAccess())`.
2. If `expected != null`, build the found side with `VerifierInventorySide.ofContainer(container, expected)`, inheriting the expected side's overlay type, compound data, and disabled slots.
3. Else, if the block-entity template exists, use it with `VerifierInventorySide.ofContainer(container, foundTemplate)`.
4. Else, derive the overlay type with `InventoryOverlay.getBestInventoryType(container, new CompoundData())` and build the side from that type.

The result is always `new VerifierInventoryPreview(pos, expected, found)`. The `@Nullable` annotation is defensive only; every branch returns an instance, which is why callers can store it directly. The disabled-slot metadata only exists in the expected or block-entity templates, so the generic fallback cannot mark crafter-disabled slots.

---

## 20. `isBoundSlot()`

```java
private static boolean isBoundSlot(Slot slot)
```

Combines a reference-identity check (`slot.container == boundContainer`) with `isCandidateContainerSlot(slot)`. Identity rather than `equals` is required because `Container` implementations generally do not define value equality and the bound object is the exact live menu container. The candidate check excludes the player inventory and result slots even if the menu happens to reuse one of those container objects.

---

## 21. `isCandidateContainerSlot()`

```java
private static boolean isCandidateContainerSlot(Slot slot)
```

Returns `false` for slots backed by the player `Inventory` or by a `ResultContainer`; all other slots are candidates. This is how the overlay avoids coloring the player's own 36 slots and the crafting-output slot, which are present in most container menus. It does not require the container to be non-`null`: a null backing container passes this test, but the subsequent size comparison in `bindOpenContainer` dereferences it and would fail with a `NullPointerException` before any binding is stored.

---

## 22. `refreshOpenContainerPreviewIfChanged()`

```java
private static void refreshOpenContainerPreviewIfChanged()
```

Returns immediately when `boundContainer` or `boundPos` is `null`. Otherwise it computes `inventorySignature(boundContainer)` and compares it with `boundContainerSignature`; on a difference it rebuilds `boundPreview` through `createOpenContainerPreview(boundPos, boundContainer, boundExpected)` and stores the new signature. This is the lazy safety net for content changes that do not arrive through the container packet handlers; it runs once per extracted slot, so the signature calculation (item identity plus count per slot) is on the hot render path.

---

## 23. `inventorySignature()`

```java
private static int inventorySignature(Container container)
```

Builds an `int` hash seeded with `1`, mixing in `getContainerSize()` and then, for every slot, either `System.identityHashCode(stack.getItem())` and `stack.getCount()` for a present stack or two multiplier-only steps for an empty one. The item identity (not `ItemStack` identity) means two equal items hash the same, and components, damage, and custom names are ignored, so a change that keeps item and count constant is invisible to the refresh check. The signature is used only for change detection, not for equality or persistence.

---

## 24. `renderSide()`

```java
private static void renderSide(GuiContext ctx, VerifierInventoryPreview preview, @Nullable VerifierInventorySide side, SideMetrics metrics,
                                   boolean colorSlots, int x, int y, int mouseX, int mouseY)
```

Draws one inventory column with malilib, falling back for an absent side:

1. Choose `inventory = side != null ? side.inventory() : new SimpleContainer(metrics.totalSlots())`, `type = side != null ? side.type() : InventoryOverlayType.GENERIC`, and `disabledSlots = side != null ? side.disabledSlots() : Set.of()`.
2. `InventoryOverlay.renderInventoryBackground(ctx, type, x, y, metrics.slotsPerRow(), metrics.totalSlots())`.
3. Install `infoOverlayInstance = new VerifierInventoryOverlay(preview, colorSlots)`.
4. `InventoryOverlay.renderInventoryStacks(ctx, type, inventory, x + metrics.slotOffsetX(), y + metrics.slotOffsetY(), metrics.slotsPerRow(), 0, inventory.getContainerSize(), disabledSlots, mouseX, mouseY)`.
5. Clear `infoOverlayInstance`.

During step 4 the inventory mixin replaces every `renderStackAt` with a call into `infoOverlayInstance.drawStackInternal` using a synthetic `Slot` and then calls `finalizeDrawStackInternal`; the mixin also nulls `infoOverlayInstance` at `RETURN` of `renderInventoryStacks`, so step 5 is the normal-path cleanup rather than the only one. The disabled-slot set is forwarded so a crafter's disabled grid positions are not drawn as active slots.

---

## 25. `SideMetrics` (record)

```java
private record SideMetrics(int width, int height, int slotsPerRow, int slotOffsetX, int slotOffsetY, int totalSlots)
```

Private immutable carrier for one column's geometry. It exists because `InventoryProperties` is a reusable malilib temporary object (`getInventoryPropsTemp`) whose values could change before a later draw; copying the six integers decouples layout from that shared instance. The record has the implicit canonical constructor only — no compact constructor, no validation, no defensive copies — and is produced exclusively by `of`.

| Component | Type | Description |
|-----------|------|-------------|
| `width` | `int` | Background width in pixels. |
| `height` | `int` | Background height in pixels. |
| `slotsPerRow` | `int` | Slots drawn per row. |
| `slotOffsetX` | `int` | Horizontal offset from background origin to the slot grid. |
| `slotOffsetY` | `int` | Vertical offset from background origin to the slot grid. |
| `totalSlots` | `int` | Slot count represented by the background. |

---

## 26. `of()` (SideMetrics)

```java
private static SideMetrics of(@Nullable VerifierInventorySide side)
```

For a non-null side, reads `side.properties()` and copies `width`, `height`, `slotsPerRow`, `slotOffsetX`, `slotOffsetY`, and `totalSlots` into the record. For `null`, asks `InventoryOverlay.getInventoryPropsTemp(InventoryOverlayType.GENERIC, 0)` for the empty generic geometry and copies the same fields. `properties()` itself calls `InventoryOverlay.getInventoryPropsTemp(this.type, this.inventory.getContainerSize())`, so both branches read the same shared temporary and immediately copy out of it; the method keeps no reference to the malilib object.

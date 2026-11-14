# GuiLvcConfigs

> **Software Detailed Documentation:** [GuiLvcConfigs_SDD.md](./GuiLvcConfigs_SDD.md)  
> **Source File:** [GuiLvcConfigs.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/GuiLvcConfigs.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [GuiLvcConfigs (Constructor)](#guilvcconfigs-constructor)
- [initGui](#initgui)
- [useKeybindSearch](#usekeybindsearch)
- [getConfigs](#getconfigs)
- [useAllTab](#usealltab)
- [getAllConfigs](#getallconfigs)
- [createButton](#createbutton)
- [ConfigGuiTab (enum)](#configguitab-enum)
- [ConfigGuiTab (Constructor)](#configguitab-constructor)
- [getDisplayName](#getdisplayname)
- [ButtonListener (record)](#buttonlistener-record)
- [actionPerformedWithButton](#actionperformedwithbutton)
- [See Also](#see-also)


## Usage

`GuiLvcConfigs` is Gitmatica's config screen: it shows the four generic toggles from `LvcConfigs.Generic.OPTIONS` and the seven hotkeys from `LvcHotkeys.HOTKEY_LIST`. ModMenu instantiates it with the no-arg constructor (`GitmaticaModMenuIntegration` then calls `setParent`), and Litematica's config-screen registry stores `GuiLvcConfigs::new` through `GitmaticaInitialization`. The screen extends malilib's `GuiConfigsBase` for the option list and search field, implements `IConfigGuiAllTab` to expose the shared "All" tab, and builds its own All/Generic/Hotkeys button strip in `initGui`. Callers configure nothing; creating the screen and opening it is sufficient.

---

## Decomposition Diagram

Function-level call decomposition for `GuiLvcConfigs.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/gui/GuiLvcConfigs.java
skinparam packageStyle rectangle

rectangle "GuiLvcConfigs.java" <<FileLevel>> as file_GuiLvcConfigs {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_GuiLvcConfigs {
    component "GuiLvcConfigs.java::<b>GuiLvcConfigs()</b>" <<FunctionLevel>> as m_1
    component "GuiLvcConfigs.java::<b>actionPerformedWithButton()</b>" <<FunctionLevel>> as m_2
    component "GuiLvcConfigs.java::<b>createButton()</b>" <<FunctionLevel>> as m_3
    component "GuiLvcConfigs.java::<b>getAllConfigs()</b>" <<FunctionLevel>> as m_4
    component "GuiLvcConfigs.java::<b>getConfigs()</b>" <<FunctionLevel>> as m_5
    component "GuiLvcConfigs.java::<b>getDisplayName()</b>" <<FunctionLevel>> as m_6
    component "GuiLvcConfigs.java::<b>initGui()</b>" <<FunctionLevel>> as m_7
    component "GuiLvcConfigs.java::<b>useAllTab()</b>" <<FunctionLevel>> as m_8
    component "GuiLvcConfigs.java::<b>useKeybindSearch()</b>" <<FunctionLevel>> as m_9
  }
}

cloud "addButton()" as ext_1
cloud "getWidth()" as ext_2

m_2 --> m_7
m_3 <--> m_6
m_3 --> ext_1
m_3 --> ext_2
m_5 <--> m_4
m_7 --> m_7
m_7 <--> m_3
@enduml
```

PlantUML sources: [light theme](GuiLvcConfigs_decomposition_light.puml) · [dark theme](GuiLvcConfigs_decomposition_dark.puml)

---

## Fields

- `selectedTab` (`ConfigGuiTab`)  -  Currently displayed tab, initialised to `ConfigGuiTab.GENERIC` and reassigned only by `ButtonListener.actionPerformedWithButton`; read by `useKeybindSearch`, `getConfigs`, and `createButton`, and preserved across `initGui` rebuilds.

---

## GuiLvcConfigs (Constructor)

### Signature
```java
public GuiLvcConfigs()
```

### Description
Forwards `(10, 50, LvcReference.MOD_ID, null, "gitmatica.gui.title.configs", LvcReference.MOD_VERSION)` to `GuiConfigsBase`: the option-list origin, the mod id, a `null` parent screen, the title key, and the mod version as the title's translation argument. The translated title reads `Gitmatica Configs - <version>`; no disk access or validation happens here.

### Parameters
None.

### Returns
`GuiLvcConfigs` instance.

---

## initGui

### Signature
```java
public void initGui()
```

### Description
Calls `super.initGui()`, empties the inherited option collection with `clearOptions()`, then creates one tab button per `ConfigGuiTab` value at `y = 26`, starting at `x = 10` and advancing by each button's width plus `2`. It does not add option rows itself; those come from `getConfigs`. `selectedTab` is intentionally not reset, so a rebuild keeps the current tab.

### Parameters
None.

### Returns
`void`

---

## useKeybindSearch

### Signature
```java
protected boolean useKeybindSearch()
```

### Description
Returns `true` when the active tab is `ALL` or `HOTKEYS`, enabling malilib's keybind search for lists that contain hotkeys; `GENERIC` uses the normal option-name search.

### Parameters
None.

### Returns
`boolean`  -  `true` for the tabs whose content includes keybinds.

---

## getConfigs

### Signature
```java
public List<ConfigOptionWrapper> getConfigs()
```

### Description
Supplies the option wrappers for the active tab: `getAllConfigs()` for `ALL`, `ConfigOptionWrapper.createFor(LvcConfigs.Generic.OPTIONS)` for `GENERIC`, and `ConfigOptionWrapper.createFor(LvcHotkeys.HOTKEY_LIST)` for the remaining `HOTKEYS` case.

### Parameters
None.

### Returns
`List<ConfigOptionWrapper>`  -  newly created wrappers over the selected tab's static option list.

---

## useAllTab

### Signature
```java
public boolean useAllTab()
```

### Description
Always returns `true`, declaring that this screen provides the shared "All" tab advertised by `IConfigGuiAllTab`. The combined list itself is built by `getAllConfigs`.

### Parameters
None.

### Returns
`boolean`  -  always `true`.

---

## getAllConfigs

### Signature
```java
public List<ConfigOptionWrapper> getAllConfigs()
```

### Description
Builds a new `ArrayList` containing the generic options first and the hotkey list second, preserving each source list's declared order. The source lists are not modified.

### Parameters
None.

### Returns
`List<ConfigOptionWrapper>`  -  all Gitmatica options in one mutable list.

---

## createButton

### Signature
```java
private int createButton(int x, int y, ConfigGuiTab tab)
```

### Description
Creates a `ButtonGeneric` at `x`/`y` with width `-1` (sized to its label) and height `20`, disables it when it represents the already selected tab, and registers a `ButtonListener` for it. Returns the horizontal step to the next button.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `x` | `int` | Left edge of the button in screen coordinates. |
| `y` | `int` | Top edge of the button; `initGui` passes `26`. |
| `tab` | `ConfigGuiTab` | Tab whose display name labels the button and whose selection the listener applies. |

### Returns
`int`  -  `button.getWidth() + 2`, the offset to the next tab button.

---

## ConfigGuiTab (enum)

### Signature
```java
private enum ConfigGuiTab
```

### Description
Private tab model with three constants: `ALL` uses `IConfigGuiAllTab.getTranslationKey()` for its shared "All" label, while `GENERIC` and `HOTKEYS` borrow Litematica's keys `"litematica.gui.button.config_gui.generic"` and `"litematica.gui.button.config_gui.hotkeys"` so the tabs read like Litematica's own config screen. Each constant stores its `translationKey`, which `getDisplayName` translates; `initGui` iterates `values()` to build the strip.

### Parameters
None.

### Returns
`ConfigGuiTab`  -  the private tab enum.

---

## ConfigGuiTab (Constructor)

### Signature
```java
private ConfigGuiTab(String translationKey)
```

### Description
Enum constructor (implicitly private) that stores the label key for the constant; it is called only by the three constant declarations.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `translationKey` | `String` | Translation key resolved by `getDisplayName`. |

### Returns
`ConfigGuiTab` instance.

---

## getDisplayName

### Signature
```java
private String getDisplayName()
```

### Description
Returns `StringUtils.translate(translationKey)`, the localized label used for the tab button and never cached.

### Parameters
None.

### Returns
`String`  -  localized tab label.

---

## ButtonListener (record)

### Signature
```java
private record ButtonListener(ConfigGuiTab tab, GuiLvcConfigs parent) implements IButtonActionListener
```

### Description
Private record adapter that applies a tab selection to the owning screen. The `tab` component is the tab to activate and `parent` is the `GuiLvcConfigs` instance whose list and tab strip must be rebuilt.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `tab` | `ConfigGuiTab` | Tab to select when the button is clicked. |
| `parent` | `GuiLvcConfigs` | Screen whose `selectedTab`, list widget, and tab strip are updated. |

### Returns
`ButtonListener` instance.

---

## actionPerformedWithButton

### Signature
```java
public void actionPerformedWithButton(ButtonBase button, int mouseButton)
```

### Description
Assigns `parent.selectedTab = tab`, calls `parent.reCreateListWidget()` to rebuild the option list for the new tab, resets the rebuilt widget's scrollbar via `Objects.requireNonNull(parent.getListWidget()).resetScrollbarPosition()`, and finally calls `parent.initGui()` so the clicked button is recreated in the disabled state. The button and mouse-button arguments are unused.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `button` | `ButtonBase` | Clicked button; not inspected. |
| `mouseButton` | `int` | Mouse button index; not inspected. |

### Returns
`void`

---

## See Also

- **Software Detailed Design:** [GuiLvcConfigs_SDD.md](./GuiLvcConfigs_SDD.md)
- **Related:** [`LvcConfigs`](../config/LvcConfigs.md), [`LvcHotkeys`](../config/LvcHotkeys.md), [`LvcReference`](../LvcReference.md)

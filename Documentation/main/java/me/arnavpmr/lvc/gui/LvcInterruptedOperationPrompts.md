# LvcInterruptedOperationPrompts

> **Software Detailed Documentation:** [LvcInterruptedOperationPrompts_SDD.md](./LvcInterruptedOperationPrompts_SDD.md)  
> **Source File:** [LvcInterruptedOperationPrompts.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/LvcInterruptedOperationPrompts.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [LvcInterruptedOperationPrompts (Constructor)](#lvcinterruptedoperationprompts-constructor)
- [cancelInterruptedNonWorldOperationsOnWorldJoin](#cancelinterruptednonworldoperationsonworldjoin)
- [cleanupInterruptedNonWorldOperation](#cleanupinterruptednonworldoperation)
- [isNonWorldMutatingOperation](#isnonworldmutatingoperation)
- [showCancelledOperationDialog](#showcancelledoperationdialog)
- [showUnreadableRecoveryDataDialog](#showunreadablerecoverydatadialog)
- [See Also](#see-also)


## Usage

`LvcInterruptedOperationPrompts` runs once after a world joins, from `GitmaticaWorldLoadListener.onWorldLoadPost`, and clears the leftovers of operations that were interrupted by the previous shutdown. It walks every child directory of the LVC repositories root, reads each operation journal, and silently cancels the journal entries whose operations do not mutate the world (`INIT`, `SAVE`, `UPDATE_AREAS`) because those can never need recovery. World-mutating operations are deliberately left alone: they are reported later by the project-facing recovery prompt. Corrupt journal files are quarantined, and the player is told about either outcome through a notice dialog opened on the client thread.

---

## Decomposition Diagram

Function-level call decomposition for `LvcInterruptedOperationPrompts.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/gui/LvcInterruptedOperationPrompts.java
skinparam packageStyle rectangle

rectangle "LvcInterruptedOperationPrompts.java" <<FileLevel>> as file_LvcInterruptedOperationPrompts {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcInterruptedOperationPrompts {
    component "LvcInterruptedOperationPrompts.java::<b>LvcInterruptedOperationPrompts()</b>" <<FunctionLevel>> as m_1
    component "LvcInterruptedOperationPrompts.java::<b>cancelInterruptedNonWorldOperationsOnWorldJoin()</b>" <<FunctionLevel>> as m_2
    component "LvcInterruptedOperationPrompts.java::<b>cleanupInterruptedNonWorldOperation()</b>" <<FunctionLevel>> as m_3
    component "LvcInterruptedOperationPrompts.java::<b>isNonWorldMutatingOperation()</b>" <<FunctionLevel>> as m_4
    component "LvcInterruptedOperationPrompts.java::<b>showCancelledOperationDialog()</b>" <<FunctionLevel>> as m_5
    component "LvcInterruptedOperationPrompts.java::<b>showUnreadableRecoveryDataDialog()</b>" <<FunctionLevel>> as m_6
  }
}

cloud "corruptPaths()" as ext_12
cloud "debug()" as ext_10
cloud "delete()" as ext_8
cloud "deleteRecursivelyIfExists()" as ext_5
cloud "displayOperation()" as ext_9
cloud "execute()" as ext_13
cloud "gitLocalDirectory()" as ext_6
cloud "operation()" as ext_4
cloud "quarantineCorruptJournals()" as ext_11
cloud "read()" as ext_3
cloud "reposDirectory()" as ext_1
cloud "resolve()" as ext_7
cloud "warn()" as ext_2

m_2 --> ext_1
m_2 <--> m_3
m_2 --> ext_2
m_2 --> m_5
m_2 --> m_6
m_3 --> ext_3
m_3 --> ext_4
m_3 <--> m_4
m_3 --> ext_5
m_3 --> ext_6
m_3 --> ext_7
m_3 --> ext_8
m_3 --> ext_9
m_3 --> ext_10
m_3 --> ext_11
m_3 --> ext_12
m_3 --> ext_2
m_5 --> ext_13
m_6 --> ext_13
@enduml
```

PlantUML sources: [light theme](LvcInterruptedOperationPrompts_decomposition_light.puml) · [dark theme](LvcInterruptedOperationPrompts_decomposition_dark.puml)

---

## LvcInterruptedOperationPrompts (Constructor)

### Signature
```java
private LvcInterruptedOperationPrompts()
```

### Description
Private no-op constructor that prevents instantiation of this static utility class.

### Parameters
None.

### Returns
`LvcInterruptedOperationPrompts` instance.

---

## cancelInterruptedNonWorldOperationsOnWorldJoin

### Signature
```java
public static void cancelInterruptedNonWorldOperationsOnWorldJoin(Minecraft minecraft)
```

### Description
Resolves `LvcProjectPaths.reposDirectory(minecraft.gameDirectory.toPath())` and returns immediately when it is not a directory. It lists every child of that root, runs `cleanupInterruptedNonWorldOperation` on each, and accumulates a flag for successfully quarantined corrupt journals. Afterwards it shows the "operations cancelled" dialog if anything was cancelled, otherwise the "recovery data unreadable" dialog if corrupt data was quarantined; a scan failure is logged at warn level and ends the method quietly.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `minecraft` | `Minecraft` | Client instance; its game directory locates the repositories root and its executor is used to open the dialog. |

### Returns
`void`

---

## cleanupInterruptedNonWorldOperation

### Signature
```java
private static boolean cleanupInterruptedNonWorldOperation(Path repositoryDirectory, List<String> cancelledOperations)
```

### Description
Reads the repository's operation journal and returns `false` when there is no entry or the recorded operation is not one of `INIT`, `SAVE`, or `UPDATE_AREAS`. Otherwise it deletes the staging data - for `INIT` the whole repository directory, since the project was never created, and for the others `.git/lvc-staging` (or `lvc-staging` when no `.git` exists) plus the journal - appends the translated operation name to `cancelledOperations`, and logs a debug line with the repository, operation, and phase. A `CorruptJournalException` path quarantines the bad journal files and returns `true` on success; any other failure is logged at warn level and returns `false`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | One child directory of the LVC repositories root. |
| `cancelledOperations` | `List<String>` | Output list receiving the display name of each cancelled operation. |

### Returns
`boolean`  -  `true` only when corrupt journal files were successfully quarantined, signalling that the unreadable-data notice should be shown.

---

## isNonWorldMutatingOperation

### Signature
```java
private static boolean isNonWorldMutatingOperation(LvcOperationJournal.Operation operation)
```

### Description
Returns `true` for `INIT`, `SAVE`, and `UPDATE_AREAS` and `false` for every other journal operation. Those three never touch world blocks, so an interrupted run leaves nothing to restore and the journal can simply be discarded.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `operation` | `LvcOperationJournal.Operation` | Operation parsed from a journal entry; must not be `null`. |

### Returns
`boolean`  -  `true` when the operation is safe to cancel without recovery.

---

## showCancelledOperationDialog

### Signature
```java
private static void showCancelledOperationDialog(Minecraft minecraft, List<String> cancelledOperations)
```

### Description
Deduplicates the cancelled names with a `LinkedHashSet` (preserving first-seen order), joins them with `", "`, and picks `gitmatica.gui.message.lvc_project.interrupted_operation_cancelled` for one name or `..._interrupted_operations_cancelled` for several. It then schedules a `GuiLvcNoticeDialog` through `minecraft.execute`, parented to the current screen, with the red `0xFFFF5555` text colour and the joined names as the single translation argument.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `minecraft` | `Minecraft` | Client whose executor opens the dialog and whose current screen becomes the parent. |
| `cancelledOperations` | `List<String>` | Display names collected during the scan; may contain duplicates. |

### Returns
`void`

---

## showUnreadableRecoveryDataDialog

### Signature
```java
private static void showUnreadableRecoveryDataDialog(Minecraft minecraft)
```

### Description
Schedules a `GuiLvcNoticeDialog` through `minecraft.execute` with the title key `gitmatica.gui.title.lvc_project.operation_cancelled`, the message key `gitmatica.gui.message.lvc_project.recovery_data_unreadable`, and the same red text colour, with no format arguments. It is shown only when no operation was cancelled but at least one corrupt journal was quarantined.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `minecraft` | `Minecraft` | Client whose executor opens the dialog and whose current screen becomes the parent. |

### Returns
`void`

---

## See Also

- **Software Detailed Design:** [LvcInterruptedOperationPrompts_SDD.md](./LvcInterruptedOperationPrompts_SDD.md)

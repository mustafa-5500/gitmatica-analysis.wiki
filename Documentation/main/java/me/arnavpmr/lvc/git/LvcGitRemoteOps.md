# LvcGitRemoteOps

> **Software Detailed Documentation:** [LvcGitRemoteOps_SDD.md](./LvcGitRemoteOps_SDD.md)  
> **Source File:** [LvcGitRemoteOps.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/git/LvcGitRemoteOps.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [LvcGitRemoteOps (Constructor)](#lvcgitremoteops-constructor)
- [hasRemote](#hasremote)
- [remoteOriginUrl](#remoteoriginurl)
- [setRemote](#setremote)
- [push](#push)
- [pull](#pull)
- [describeRemoteFailure](#describeremotefailure)
- [isSshRemoteUrl](#issshremoteurl)
- [collectThrowableMessages](#collectthrowablemessages)
- [See Also](#see-also)


## Usage

`LvcGitRemoteOps` manages the single `origin` remote of an LVC repository and the push/pull actions the project GUI exposes. `GuiLvcProjectManager` and `GuiLvcProjectController` call `remoteOriginUrl` to populate and validate the remote-URL field, `GuiLvcProjectController` and `GuiLvcProjectCommandListeners` call `push`, and the command listener also routes every transport failure through `describeRemoteFailure` before showing it to the player. Every public method except `describeRemoteFailure` opens the repository from the given path, so they throw `IOException` when the path is not a Git repository, and the network calls are blocking. Only HTTPS and local file remotes work in this build: `setRemote` rejects SSH URLs before they are stored, and there is no credential flow for private remotes.

---

## Decomposition Diagram

Function-level call decomposition for `LvcGitRemoteOps.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/git/LvcGitRemoteOps.java
skinparam packageStyle rectangle

rectangle "LvcGitRemoteOps.java" <<FileLevel>> as file_LvcGitRemoteOps {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcGitRemoteOps {
    component "LvcGitRemoteOps.java::<b>LvcGitRemoteOps()</b>" <<FunctionLevel>> as m_1
    component "LvcGitRemoteOps.java::<b>collectThrowableMessages()</b>" <<FunctionLevel>> as m_2
    component "LvcGitRemoteOps.java::<b>describeRemoteFailure()</b>" <<FunctionLevel>> as m_3
    component "LvcGitRemoteOps.java::<b>hasRemote()</b>" <<FunctionLevel>> as m_4
    component "LvcGitRemoteOps.java::<b>isSshRemoteUrl()</b>" <<FunctionLevel>> as m_5
    component "LvcGitRemoteOps.java::<b>pull()</b>" <<FunctionLevel>> as m_6
    component "LvcGitRemoteOps.java::<b>push()</b>" <<FunctionLevel>> as m_7
    component "LvcGitRemoteOps.java::<b>remoteOriginUrl()</b>" <<FunctionLevel>> as m_8
    component "LvcGitRemoteOps.java::<b>setRemote()</b>" <<FunctionLevel>> as m_9
  }
}

cloud "configureRemoteTracking()" as ext_6
cloud "contains()" as ext_1
cloud "currentBranch()" as ext_3
cloud "indexOf()" as ext_2
cloud "pushBranchRef()" as ext_4
cloud "save()" as ext_7
cloud "setString()" as ext_5

m_3 <--> m_2
m_3 --> ext_1
m_4 <--> m_8
m_5 --> ext_1
m_5 --> ext_2
m_6 --> ext_3
m_6 <--> m_6
m_6 --> m_9
m_7 --> ext_4
m_7 <--> m_7
m_7 --> m_9
m_9 <--> m_5
m_9 --> ext_5
m_9 --> ext_6
m_9 --> ext_7
@enduml
```

PlantUML sources: [light theme](LvcGitRemoteOps_decomposition_light.puml) · [dark theme](LvcGitRemoteOps_decomposition_dark.puml)

---

## LvcGitRemoteOps (Constructor)

### Signature
```java
private LvcGitRemoteOps()
```

### Description
Empty private constructor that keeps the static helper non-instantiable.

### Parameters
None.

### Returns
`LvcGitRemoteOps` instance.

---

## hasRemote

### Signature
```java
public static boolean hasRemote(Path repositoryDirectory) throws IOException
```

### Description
Reports whether `origin` has a non-blank URL, by delegating to `remoteOriginUrl` and treating both `null` and whitespace-only values as absent. `GuiLvcProjectController` uses it to decide whether a push is possible before offering the action.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Directory passed to `Git.open`; must contain a Git repository. |

### Returns
`boolean` - `true` when a non-blank `remote.origin.url` is configured.

---

## remoteOriginUrl

### Signature
```java
public static String remoteOriginUrl(Path repositoryDirectory) throws IOException
```

### Description
Opens the repository and reads `remote.origin.url` from its config. It returns the stored value verbatim (no trimming) and returns `null` when the key is missing; the missing `@Nullable` annotation means callers must treat `null` as a normal outcome.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Directory passed to `Git.open`. |

### Returns
`String` - the configured origin URL, or `null` when `origin` is not configured.

---

## setRemote

### Signature
```java
public static void setRemote(Path repositoryDirectory, String remoteUrl) throws IOException
```

### Description
Stores a new `origin` URL after validating it: the value is trimmed, a blank value raises `IllegalArgumentException("Remote Git URL must not be blank")`, and an SSH-style value raises `IllegalArgumentException("SSH remotes are not supported in this Gitmatica build. Use an HTTPS or local file remote.")` via `isSshRemoteUrl`. It then writes `remote.origin.url`, `remote.origin.fetch` as `+refs/heads/*:refs/remotes/origin/*`, calls `LvcGitBranchMetadata.configureRemoteTracking` to add the `branch.<name>` keys, and saves the config once. No other URL validation (reachability, scheme support beyond SSH) is performed.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Directory passed to `Git.open`. |
| `remoteUrl` | `String` | New origin URL; surrounding whitespace is stripped before validation and storage. |

### Returns
`void`

---

## push

### Signature
```java
public static List<String> push(Path repositoryDirectory) throws GitAPIException, IOException
```

### Description
Pushes the LVC history branch to `origin` and returns one string per remote update, formatted as `<remote ref name>: <RemoteRefUpdate.Status>`. The branch is chosen by `LvcGitBranchMetadata.pushBranchRef`, so a detached repository fails with `IOException` before any transport is opened. Transport and authentication problems surface as `GitAPIException`; an empty list means JGit reported no remote updates.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository to push from; must be on a local branch. |

### Returns
`List<String>` - immutable, possibly empty, list of human-readable update statuses.

---

## pull

### Signature
```java
public static String pull(Path repositoryDirectory) throws GitAPIException, IOException
```

### Description
Updates the current branch from `origin` with JGit's pull. `LvcGitBranchOps.currentBranch` runs first purely as a guard, so a detached HEAD fails with `IOException("LVC repository is not on a local branch")` instead of pulling into nowhere. The result is reported as `"OK"` when JGit's `PullResult.isSuccessful()` is true and `"FAILED"` otherwise; because JGit updates the working tree before reporting a merge status, `"FAILED"` does not mean the working tree is unchanged.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository to pull into; must be on a local branch with a configured `origin`. |

### Returns
`String` - `"OK"` or `"FAILED"`.

---

## describeRemoteFailure

### Signature
```java
public static String describeRemoteFailure(Throwable throwable)
```

### Description
Turns a JGit transport failure into a message meant for the player. It starts from `throwable.getMessage()` (or the simple class name when the message is null) and scans the whole cause chain: a message containing `not authorized` or `CredentialsProvider has been registered` appends the private-HTTPS explanation, a message containing `ssh` or `SSH` appends the SSH-unsupported explanation, and anything else is returned unchanged. Detection is a case-sensitive substring match on the concatenated chain.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `throwable` | `Throwable` | Failure caught from `push` or `pull`; its cause chain is inspected. |

### Returns
`String` - the display message, with a remediation hint appended when a known transport limitation was recognised.

---

## isSshRemoteUrl

### Signature
```java
private static boolean isSshRemoteUrl(String remoteUrl)
```

### Description
Classifies a URL as SSH-like. `ssh://` and `git+ssh://` prefixes match case-insensitively; any other value containing `://` is not SSH; and an scp-style `user@host:path` matches when the `@` is not the first character, the `:` follows it, and there is no `/` before that `:` (or no `/` at all). This is what makes `setRemote` reject `git@github.com:example/repo.git` while accepting `https://` and `file:` URLs.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `remoteUrl` | `String` | Already trimmed candidate URL. |

### Returns
`boolean` - `true` when the value looks like an SSH remote.

---

## collectThrowableMessages

### Signature
```java
private static String collectThrowableMessages(Throwable throwable)
```

### Description
Walks the cause chain from the given throwable to the root and concatenates every non-null message, each terminated by a newline, so `describeRemoteFailure` can search the entire chain rather than only the top-level message.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `throwable` | `Throwable` | Failure whose cause chain is flattened. |

### Returns
`String` - newline-separated messages; empty when no cause has a message.

---

## See Also

- **Software Detailed Design:** [LvcGitRemoteOps_SDD.md](./LvcGitRemoteOps_SDD.md)

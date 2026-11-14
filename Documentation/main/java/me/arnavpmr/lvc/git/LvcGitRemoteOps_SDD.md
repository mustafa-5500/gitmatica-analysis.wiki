# LvcGitRemoteOps — Software Detailed Design

> **API Documentation:** [LvcGitRemoteOps.md](./LvcGitRemoteOps.md)  
> **Source File:** [LvcGitRemoteOps.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/git/LvcGitRemoteOps.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Constructor](#4-constructor)
- [5. `hasRemote()`](#5-hasremote)
- [6. `remoteOriginUrl()`](#6-remoteoriginurl)
- [7. `setRemote()`](#7-setremote)
- [8. `push()`](#8-push)
- [9. `pull()`](#9-pull)
- [10. `describeRemoteFailure()`](#10-describeremotefailure)
- [11. `isSshRemoteUrl()`](#11-issshremoteurl)
- [12. `collectThrowableMessages()`](#12-collectthrowablemessages)


## Usage

`LvcGitRemoteOps` is the network-facing part of the project GUI: the remote-URL field of `GuiLvcProjectManager`, the push path in `GuiLvcProjectController` and the remote commands in `GuiLvcProjectCommandListeners` all end up here. Calls happen on the client thread and are blocking — JGit performs the transport handshake and object transfer inline — so a push to a slow remote stalls the caller. Every method opens its own `Git` handle from the repository path and closes it, and the class keeps no state between calls. There is no credential provider and no SSH support in this build, which is why the failure-message helper exists: JGit's raw transport text is not actionable for a player.

---

## 1. Overview

The class owns the one remote Gitmatica ever configures: `origin`. Writing it means creating `remote.origin.url`, a `+refs/heads/*:refs/remotes/origin/*` fetch spec and the matching `branch.<name>.remote` / `branch.<name>.merge` keys, all in a single config save; reading it means a plain config lookup. On top of the configuration it exposes push and pull: `push` sends the history branch resolved by `LvcGitBranchMetadata`, while `pull` works on the checked-out branch after a `LvcGitBranchOps.currentBranch` guard, so a detached repository fails with a clear repository error instead of pushing or pulling an ambiguous ref.

The design constraints are visible in the validation: SSH-style remotes are rejected at write time because the build has no SSH transport, private HTTPS remotes fail at push time because no credentials are registered, and `describeRemoteFailure` translates both cases into a fixed hint appended to the JGit message. Pull is guarded by `LvcGitBranchOps.currentBranch`, which throws for a detached HEAD, and its `"OK"`/`"FAILED"` string is a UI-level summary rather than a status object.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcGitRemoteOps.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.git;
```

```java
import java.io.IOException;
import java.nio.file.Path;
import java.util.ArrayList;
import java.util.List;
import java.util.Objects;
import org.eclipse.jgit.api.Git;
import org.eclipse.jgit.api.PullResult;
import org.eclipse.jgit.api.errors.GitAPIException;
import org.eclipse.jgit.lib.StoredConfig;
import org.eclipse.jgit.transport.PushResult;
```

- JGit API (`Git`, `PullResult`, `GitAPIException`)  -  opening the repository, running pull, and signalling transport failures.
- JGit transport (`PushResult`)  -  per-remote update statuses collected by `push`.
- JGit config (`StoredConfig`)  -  the object written by `setRemote` before it is saved.
- Java (`IOException`, `Path`, `ArrayList`, `List`, `Objects`)  -  repository access by path, the mutable status list and the null guard on `remoteUrl`.

---

## 3. Class Declaration

```java
public final class LvcGitRemoteOps
{
```

`public final` with a private constructor: a stateless static facade, public because GUI controller and command classes in `me.arnavpmr.lvc.gui` call it across package boundaries.

---

## 4. Constructor

```java
private LvcGitRemoteOps()
```

Empty private constructor; the class holds no fields and all operations are static.

---

## 5. `hasRemote()`

```java
public static boolean hasRemote(Path repositoryDirectory) throws IOException
```

Delegates to `remoteOriginUrl` and returns `remoteUrl != null && !remoteUrl.isBlank()`, so an `origin` section whose `url` key is empty is treated the same as no remote at all. The `IOException` from opening the repository propagates unchanged; there is no separate transport probe, so a configured but unreachable remote still counts as present.

---

## 6. `remoteOriginUrl()`

```java
public static String remoteOriginUrl(Path repositoryDirectory) throws IOException
```

Opens the repository once and returns `getConfig().getString("remote", "origin", "url")`, which is `null` when the section or key is absent. The value is returned exactly as stored — `setRemote` is what trims input — so callers that compare remotes see the persisted form. This is the lowest-level read in the class and `hasRemote` is built on it.

---

## 7. `setRemote()`

```java
public static void setRemote(Path repositoryDirectory, String remoteUrl) throws IOException
```

Validation runs before the repository is opened, so an invalid URL never touches `.git/config`: `Objects.requireNonNull` rejects a null, `trim()` produces the stored value, a blank result throws `IllegalArgumentException("Remote Git URL must not be blank")`, and `isSshRemoteUrl` triggers `IllegalArgumentException("SSH remotes are not supported in this Gitmatica build. Use an HTTPS or local file remote.")`. The method then opens the repository, writes `remote.origin.url`, sets `remote.origin.fetch` to `+refs/heads/*:refs/remotes/origin/*`, calls `LvcGitBranchMetadata.configureRemoteTracking` with the same `StoredConfig` so the branch tracking keys land in the same file, and persists everything with one `config.save()`. Because the save is last, a failure while composing the config leaves the previous remote in place.

---

## 8. `push()`

```java
public static List<String> push(Path repositoryDirectory) throws GitAPIException, IOException
```

Opens the repository, resolves the ref to push with `LvcGitBranchMetadata.pushBranchRef` (which throws `IOException("LVC repository has no local branch to push")` for a detached HEAD), then calls `git.push().setRemote("origin").add(branch).call()`. Every `PushResult` is walked, and each `RemoteRefUpdate` contributes one string built from `getRemoteName()` and `getStatus()`, so a rejected non-fast-forward shows up as a readable status rather than an exception. The mutable `ArrayList` is returned as `List.copyOf(statuses)`, giving callers an immutable snapshot. Authentication and connectivity errors are JGit's `GitAPIException`; the method never inspects them.

---

## 9. `pull()`

```java
public static String pull(Path repositoryDirectory) throws GitAPIException, IOException
```

The first statement after opening the repository is `LvcGitBranchOps.currentBranch(git.getRepository())`, whose return value is discarded: it is a pure guard that makes a detached HEAD fail with `IOException("LVC repository is not on a local branch")` before any transport work. It then runs `git.pull().setRemote("origin").call()` and maps `PullResult.isSuccessful()` to `"OK"` or `"FAILED"`. Merge conflicts and missing tracking information therefore arrive as the string `"FAILED"` rather than as an exception, and JGit may already have modified the working tree by the time that status is reported.

---

## 10. `describeRemoteFailure()`

```java
public static String describeRemoteFailure(Throwable throwable)
```

Builds the display text from the top-level message, falling back to `throwable.getClass().getSimpleName()` when the message is null, and searches `collectThrowableMessages` output for two known limitations. `not authorized` or `CredentialsProvider has been registered` appends the "HTTPS private remotes need a Git credential/token flow" hint; `ssh`/`SSH` appends the "SSH remotes are not supported in this Gitmatica build" hint. The checks are case-sensitive substring tests on the flattened cause chain, and only the first matching branch applies, so an unchanged message is returned when neither pattern matches.

---

## 11. `isSshRemoteUrl()`

```java
private static boolean isSshRemoteUrl(String remoteUrl)
```

Lower-cases the candidate and returns `true` for the `ssh://` and `git+ssh://` schemes. Any other value containing `://` is immediately treated as non-SSH, which keeps `https://` and `http://` remotes acceptable; a `file:` URL without `://` falls through to the scp-style check and is accepted there because it has no `@`. What remains is the scp-like form, accepted as SSH when `@` is present and not the first character, the first `:` comes after the `@`, and no `/` appears before that `:` (or there is no `/` at all) — the shape of `git@github.com:owner/repo.git`.

---

## 12. `collectThrowableMessages()`

```java
private static String collectThrowableMessages(Throwable throwable)
```

Iterates `getCause()` from the supplied throwable to the root, appending every non-null message plus `'\n'`. It never throws and has no cycle guard, relying on JGit's failure chains being acyclic. The result is a flat string used by `describeRemoteFailure` so that a hint can match text buried in a wrapped transport exception rather than only the outermost message.

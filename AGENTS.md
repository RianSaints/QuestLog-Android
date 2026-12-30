# QuestLog Android — release sub-rules

This repository is tied to the rules of the original QuestLog repository. The original project rules govern; only sub-rules specific to presenting and publishing Android releases live here. In case of conflict, the original repository's rule wins.

## Purpose

- Present QuestLog Android and publish the official APKs.
- The source code stays private in the original repository; only the signed APK and the presentation come here.

## What never goes in

- Source code, secrets, keys, user data and internal development documentation.

## Presentation

- Lean README: icon, short description, Obtainium installation, privacy, disclosure that the project is built by an AI directed by a human, and a link to the web version.

## Each release

- Same version as QuestLog (SemVer), with a summarized changelog in plain language.
- A single universal APK per version, with a predictable name, including armv7.
- Official APK always signed with the same key, so it updates in place without deleting data.
- Before publishing, check: version, changelog, attached file and whether Obtainium recognizes the release.

## Publishing flow

- The original repository builds and signs the APK; then the file is published as a release here.
- Presentation fixes may go straight in; a new APK only after Rian tests and approves it.

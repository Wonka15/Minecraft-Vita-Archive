# Modern Legacy 0.9.6 — reported release notes

**Research entry added:** December 20, 2026  
**Version:** Modern Legacy 0.9.6  
**Platform focus:** PlayStation Vita, with additional desktop fixes mentioned in the announcement  
**Evidence status:** Community release-note text reproduced by a third-party Telegram-channel archive; not independently tested by this repository.

## Reported changes

A post indexed under the **PS Vita - Ports Collection** Telegram channel on Telemetrio reproduces an announcement headed “Modern Legacy 0.9.6.” The announcement reports the following:

### Added
- A `/locate biome` command to find the nearest specified biome, described as behaving like the Java Edition command.
- A PS Vita **Full Resolution** option under **Settings → Graphics**, intended to produce a sharper image. The announcement warns that enabling it may reduce frame rate.

### Fixed or improved
- The player-list screen now fades in and out smoothly, described as matching the original game's behavior.
- Split-screen mode changes on Windows and Linux now also work for players two, three, and four.
- Large worlds on PS Vita can again be saved and reopened when available RAM is insufficient, instead of freezing or crashing.

**Sources:**
1. [PS Vita - Ports Collection channel archive on Telemetrio](https://telemetr.io/en/channels/1664721965-psvitaport) — indexed post text containing the 0.9.6 announcement. This is a third-party channel archive, not the developer's canonical release page.
2. [r/VitaPiracy: Modern Legacy 0.9.0](https://www.reddit.com/r/VitaPiracy/comments/1yf12vm/modern_legacy_090/) — community discussion includes a December 15 comment describing a large-world save problem and a reply stating that the bug was fixed for 0.9.6. The thread also contains a December 16 request for a higher-resolution option and a reply saying a toggle could be added in a future update. These comments provide context, but do not independently test the 0.9.6 release.

## Preservation and technical significance

The reported Vita changes identify two useful areas for future technical investigation:

1. **Memory pressure and world persistence.** The announcement claims that large worlds can be saved and reopened despite insufficient available RAM, avoiding freezes or crashes. This is evidence of a reported behavioral fix, not proof of a particular implementation. Possible areas to investigate—only if lawful source or instrumentation becomes available—include save buffering, serialization strategy, allocation lifetime, temporary-file handling, and recovery behavior. Do not assume any one of these techniques was used.
2. **Resolution/performance trade-off.** The new Full Resolution setting is explicitly described as potentially lowering frame rate. This suggests a user-selectable image-quality/performance trade-off. The announcement does not specify the exact pixel dimensions, rendering pipeline, scaling method, GPU cost, or measured frame-rate impact. Those details remain unknown.

The announcement also mentions a player-list animation improvement and desktop split-screen fixes. The desktop changes should not be presented as Vita-specific improvements.

## What this does not establish

- The actual 0.9.6 VPK has not been acquired or inspected by this archive.
- No executable, binary diff, package metadata, build identifier, or source code has been analyzed for this version.
- The release date is not confirmed by the indexed announcement text; December 20, 2026 is the date this archive located and recorded the evidence, not a verified release date.
- The claimed behavior has not been independently reproduced on hardware.
- The announcement does not identify the internal code changes responsible for the memory-related fix.
- This entry does not establish that Modern Legacy is Java Edition; a Java-like command or Java-server compatibility does not establish engine lineage.

A prior informal summary mentioned baby-mob model changes and Java-server compatibility fixes. Those claims are **not supported by the 0.9.6 announcement text cited in this entry** and are deliberately not included as 0.9.6 findings.

## Distribution and rights note

This archive records release history and technical claims only. It does not host or link to the VPK, game-data archives, replacement files, proprietary assets, or leaked source code. Publicly visible download links do not establish permission to redistribute their contents.


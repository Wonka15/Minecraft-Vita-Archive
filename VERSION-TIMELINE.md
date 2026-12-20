# Minecraft on PlayStation Vita — Version Timeline

This document is a research index, not a distribution page. It records version references and historical context without hosting game files.

## How to read this timeline

- **Official release** means a release published by the relevant rights holder.
- **Community release** means a build announced or distributed by a community developer.
- **Reported** means the information comes from a community post and has not yet been independently verified.
- **Historical event** records an event's significance without implying that the underlying material is authorized for redistribution.
- Dates and version numbers should not be treated as confirmed until supported by a reliable source.

## Historical context: LCE source-code leak

The alleged **Minecraft: Legacy Console Edition source-code leak** is a separate historical event from the later **Modern Legacy** community project. Public discussion of the alleged leak appeared in February 2026, followed by press coverage in March 2026. Reporting described multi-platform material that included a PS Vita target and appeared to date from the 2014 era; exact build dates and provenance remain uncertain.

See [HISTORY.md](HISTORY.md) for sources, context, attribution limits, and the distinction between the alleged leak and later Modern Legacy releases. This repository does not mirror leaked files or proprietary game content and does not treat public availability as permission to redistribute.

## Timeline

| Version / project / event | Category | Date | Evidence / source | Verification |
|---|---|---|---|---|
| Alleged Minecraft: Legacy Console Edition source-code leak | Historical event | Public discussion located Feb 28, 2026; press coverage Mar 2, 2026 | [Historical record](HISTORY.md); [Spilled.gg report](https://spilled.gg/minecraft-legacy-console-edition-source-code-builds/); [Hidden Palace catalog entry](https://hiddenpalace.org/Assets/Minecraft_Legacy_Console_Edition/Jan_1%2C_2016_Source_Code) | Reported; provenance, authenticity, and exact build date unverified |
| Minecraft: PlayStation Vita Edition | Official product | To research | Official historical product references required | Pending |
| Minecraft Vita 0.8.7 | Community-referenced build | To verify | User-provided community archive reference; no files mirrored here | Unverified |
| Modern Legacy 0.8.8 | Community project / catalog listing | Nov 8, 2026 (catalog date) | [PS Vita Alive catalog record](https://github.com/VegettoSan/PSVitaAlive/blob/main/apps/minecraft-modern-legacy.json) lists title ID `LCEM00001`, VPK and separate game-data archive | Catalog metadata; not an independent source or architecture audit |\n| Modern Legacy 0.9.0 | Community project | Announcement date to verify | Archive-maintainer-supplied announcement documented in [HISTORY.md](HISTORY.md) | Reported feature claims; downloads intentionally omitted |
| Modern Legacy 0.9.3 | Community project | Date not established by the available screenshot | [Reddit discussion](https://www.reddit.com/r/VitaPiracy/s/pC4JvMFM66) shows a commenter sharing full data, replacement/update, and VPK download links for 0.9.3 | Community-reported; files, authorship, provenance, and licensing not independently verified |
| Modern Legacy 0.9.6 | Community project | Announcement date not confirmed; recorded Dec 20, 2026 | [0.9.6 research note](MODERN-LEGACY-0.9.6.md); [Telemetrio channel archive](https://telemetr.io/en/channels/1664721965-psvitaport); [Reddit discussion](https://www.reddit.com/r/VitaPiracy/comments/1yf12vm/modern_legacy_090/) | Reported release notes; third-party archive; VPK not inspected |
| Modern Legacy — developer architecture clarification | Community project / technical history | Dec 13, 2026 discussion | [Developer-participated Reddit discussion](https://www.reddit.com/r/Minecraftlegacymode/comments/1yjuahh/modern_legacy_release_trailer/) | Developer-described LCE-source-derived project; implementation not independently audited |\n| Modern Legacy — game-data extraction investigation | Technical report | Nov 24, 2026 | [PS Vita Alive extraction report](https://github.com/VegettoSan/PSVitaAlive/blob/main/docs/MINECRAFT_ZIP_DIRECTORY_STALL_FOLLOWUP_20261124.md) | Reported Vita hardware measurements; extraction issue unresolved |\n| LCE cross-platform architecture research | Technical research | Dec 20, 2026 | [Architecture research notes](ARCHITECTURE-RESEARCH.md); [Xbox 360 functional decompilation](https://github.com/LCERD/Minecraft-Xbox-360-Decompilation); [Wii U symbol research](https://github.com/Sekai-Moeru/MinecraftLCE) | Public project descriptions reviewed; not evidence of Modern Legacy code reuse |
| Modern Legacy — later releases | Community project | Ongoing | Official public release notes required | Pending |
| PS Vita SMP project | Community infrastructure proposal | To verify | Community announcement; operational status unconfirmed | Announcement only |

## Cross-platform architecture research

A separate research note compares public technical work involving Xbox 360, PS3, PS Vita, and Wii U. It records an Xbox 360 Title Update 2 functional-decompilation project and a Switch LCE research project's explanation of Wii U function symbols. These are research references, not proof that Modern Legacy directly used either project. See [ARCHITECTURE-RESEARCH.md](ARCHITECTURE-RESEARCH.md).

## Research rules

For each entry, record:
1. Exact project and version name.
2. Developer or publisher, only where publicly and reliably attributed.
3. Original announcement or release-note URL.
4. Publication date and, separately, the date the build was released if known.
5. Platform and compatibility notes.
6. Whether the information is verified, reported, or disputed.
7. A SHA-256 checksum only when a file is lawfully available for inspection; do not upload the file merely to record its hash.

For the original leak, additionally record the earliest verifiable public reference, what that reference actually establishes, and any uncertainty about origin or authorization. Do not identify a person as the leaker based on rumor.

Do not link to unauthorized game-file downloads. Prefer official announcements, source repositories with clear licenses, and documentation pages.

## Corrections

Open an issue or pull request with a source supporting the proposed correction. Preserve uncertainty when evidence is incomplete.


### Modern Legacy 0.9.0 — community feature announcement

A community announcement supplied to this archive describes 0.9.0 as a major update with bug fixes, hitching and FPS improvements, and quality-of-life changes. Its claimed features include minigames and PSN cross-play, world sharing between Modern Legacy players, Java texture packs, a Java-side world-transfer/conversion mod, account login, ad-hoc/LAN play, restored PSN leaderboards, Hardcore mode, persistent coordinates and day counter, Modrinth-based basic texture-pack access, render distance up to 10 (with a reported performance trade-off), revised Vita-style menus, clearer fonts, restored packs, world customization options, and further fixes.

These are announcement claims, not independently verified test results. The announcement describes separate full-data, updated-data, VPK, and Java transfer-mod components. **The external download URLs are deliberately omitted**; this archive is documentation, not a download index. The supplied announcement identifies this release as **0.9.0**, not 0.9.7.

A separate developer/community explanation says the project continues to use a Java Edition-derived foundation and does not currently provide direct Bedrock support. It mentions a Java server with Geyser as a possible indirect cross-play route, while describing direct Bedrock support as a larger future project due to protocol differences and ongoing changes. This technical description has not been independently tested or audited.

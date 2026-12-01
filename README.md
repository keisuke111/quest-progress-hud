# Quest Progress HUD

A compact client-side HUD that shows your team's FTB Quests progress without opening the quest book.

```text
Quests    508 / 4790    10.6%
[thin progress bar]
```

[CurseForge](https://www.curseforge.com/minecraft/mc-mods/quest-progress-hud) · [Releases](https://github.com/keisuke111/quest-progress-hud/releases) · [Changelog](CHANGELOG.md) · [Report a problem](https://github.com/keisuke111/quest-progress-hud/issues/new/choose)

## Features

- Completed / total quests, percentage and a progress bar, refreshed once per second.
- Track all quests or one chapter.
- Drag the HUD into place with a live layout editor; adjust size and background opacity.
- Optional visibility toggle key (unassigned by default).
- Settings are saved; config screens are available in English and Japanese.

## Requirements

- Minecraft 1.21.1, NeoForge, Java 21
- FTB Quests (NeoForge)

Install on the client. It should work in any modpack that uses FTB Quests on NeoForge 1.21.1.

| Tested by the author | NeoForge | FTB Quests |
| --- | --- | --- |
| All the Mods 10 v8.6 | 21.1.266 | 2101.1.38 |
| All the Mods 10 v8.2 | 21.1.251 | 2101.1.36 |

Played it in another pack? Reports are welcome in [Issues](https://github.com/keisuke111/quest-progress-hud/issues).

## Installation

Put the jar in your instance's `mods` folder and remove any older Quest Progress HUD jar. The HUD shows `Loading...` until quest and team data have synced.

## Settings

Open **Mods → Quest Progress HUD → Config**:

- **Edit HUD layout** — drag the HUD and preview size/opacity in a world. Save applies; Cancel or Escape discards.
- **Numeric HUD settings** — visibility, screen corner, exact offsets, size and background opacity.
- **Select chapter** — All quests (default) or a single chapter.

Bind **Toggle quest HUD** under **Options → Controls → Key Binds**. F1 hides the HUD along with the rest of the interface.

Settings are stored in `config/quest_progress_hud-client.toml`.

## How progress is counted

- Uses the synced **team's** completion data.
- **Total** is every registered quest in the selected scope, including hidden, optional and repeatable quests.
- Repeatable quests count once, by their current completion state.
- If a saved chapter does not exist in the current quest data, the HUD shows **Chapter unavailable**.

## Development

Java 21 and Gradle 9.2.1. `gradle build` compiles the mod and runs the standalone checks. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

All Rights Reserved. See [LICENSE](LICENSE).

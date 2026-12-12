<div align="center">

<img src="media/logo.png" alt="Battle Pet Utility logo" width="144">

# <span style="color:#b512fc">B</span>attle <span style="color:#b512fc">P</span>et <span style="color:#b512fc">U</span>tility<span style="color:#b512fc">!</span>

### <span style="color:#e67e23">One compact frame for pet teams, loadouts, and zone progress</span>

[![Release](https://img.shields.io/github/v/release/RGXMods/BattlePetUtility?style=for-the-badge&logo=github&color=b512fc)](https://github.com/RGXMods/BattlePetUtility/releases)
[![WoW Retail](https://img.shields.io/badge/WoW-Retail-148eff?style=for-the-badge&logo=worldofwarcraft&logoColor=white)](https://worldofwarcraft.blizzard.com/)
[![License](https://img.shields.io/github/license/RGXMods/BattlePetUtility?style=for-the-badge&color=2dc26b)](LICENSE)

[![CurseForge](https://img.shields.io/badge/CurseForge-Download-f16436?style=flat-square&logo=curseforge&logoColor=white)](https://www.curseforge.com/wow/addons/BattlePetUtility)
[![Discord](https://img.shields.io/badge/Discord-RealmGX-5865f2?style=flat-square&logo=discord&logoColor=white)](https://discord.gg/N7kdKAHVVF)

**[Features](#features) | [Installation](#installation) | [Commands](#commands) | [Compatibility](#compatibility) | [Support](#support)**

</div>

---

## <span style="color:#b512fc">What Is BPU?</span>

**Battle Pet Utility** keeps battle-pet team status, pet actions, zone
progress, and loadouts in one compact, draggable frame. It is built for normal
pet collecting and battling without opening several separate utility windows.

Battle Pet Utility is the current name of the addon formerly released as
PetBuddy2. Current installs, saved variables, documentation, and support use
the BattlePetUtility name.

## <span style="color:#b512fc">Features</span>

| | Feature | What it provides |
|---|---|---|
| | **Team HUD** | All active battle-pet slots with health and experience bars |
| | **Automatic team restore** | Saves the active team and restores it after login |
| | **Drag and drop** | Moves pets between battle slots from the frame |
| | **Ability controls** | Changes each active pet's selected abilities in place |
| | **Native loadouts** | Account-wide teams with rename, overwrite, restore, and delete |
| | **Quick actions** | Pet healing, bandages, currencies, stones, rewards, and supported consumables |
| | **Stable-master healing** | Automatic pet healing through stable masters |
| | **Zone Pet Tracker** | Zone completion, collected pets, and missing pets for supported zones |
| | **Charm totals** | Aggregates supported pet charm items and currencies |
| | **Presentation controls** | Scale, font, texture, opacity, visibility, and minimize options |

> Settings, frame position, visibility, and loadouts persist between sessions.

## <span style="color:#b512fc">Commands</span>

```text
/bpu                  # Toggle the Battle Pet Utility frame
/bpu help             # Show command help
/bpu welcome          # Toggle the login welcome message
/bpu version          # Print the installed addon version
/bpu icon on | off    # Show or hide the minimap button
```

Right-click the frame or use the minimap button's right-click to open the
options panel.

## <span style="color:#b512fc">Compatibility and Requirements</span>

- **Retail** — `120105`
- [RGX-Framework](https://github.com/RGXMods/RGX-Framework) is required.
- Twelve client locales ship with native text and English fallback.

## <span style="color:#b512fc">Installation</span>

1. Install BPU from [CurseForge](https://www.curseforge.com/wow/addons/BattlePetUtility) or [GitHub Releases](https://github.com/RGXMods/BattlePetUtility/releases).
2. Install the required [RGX-Framework](https://github.com/RGXMods/RGX-Framework) dependency if your addon manager does not resolve it automatically.
3. Launch Retail and enable both addons in the AddOns menu.
4. Type `/bpu` to open the frame.

## <span style="color:#b512fc">Configuration</span>

The options panel covers frame scale, font, texture, opacity, visibility, and
minimize behavior. Loadouts are managed from the frame itself; each entry can
be renamed, overwritten, restored, or deleted.

- **Zone tracker:** enable it to see collected and missing pets for supported modern and legacy pet zones.
- **Quick actions:** the frame exposes healing, bandages, currencies, stones, rewards, and supported consumables when they are available to your character.

## <span style="color:#b512fc">Troubleshooting</span>

- **Frame is missing** — run `/bpu` and verify the addon is enabled for the current character.
- **Minimap button is missing** — use `/bpu icon on`.
- **Team did not restore** — the addon restores the last saved team after login; resave it from the frame.
- **Pet actions are unavailable** — quick actions only appear when the item or currency is present.

## <span style="color:#b512fc">Support</span>

- **Discord:** [RealmGX](https://discord.gg/N7kdKAHVVF)
- **Issues and source:** [GitHub](https://github.com/RGXMods/BattlePetUtility)
- **Development:** [GitLab](https://gitlab.dicematrix.cloud/rgxmods/warcraft/BattlePetUtility)

## <span style="color:#b512fc">License</span>

See [`LICENSE`](LICENSE).

---

<div align="center">

**Part of the [RealmGX](https://realmgx.com) community project.**

</div>

# Recipe documentation

## Sources
| Resource | Source |
|---|---|
| mapmanager | citizenfx/cfx-server-data, pinned commit |
| oxmysql | latest overextended/oxmysql release |
| bob74_ipl | qbcore-fivem/bob74_ipl, `master` branch |
| rsg-core, rsg-character, rsg-inventory, rsg-voice, rsg-hud | Rexshack-FiveM, `main` branch |
| server.cfg | Rexshack-FiveM/txAdminRecipe, `main` branch |

All Rexshack-FiveM repos must be public, with `fxmanifest.lua` at the repo root.

## Voice
`voice_internal` starts the voice server used by rsg-voice. See https://docs.fivem.net/docs/scripting-manual/voice/

## Updating
Push resource changes to `main`; new installs pick them up. Raise `version` in `recipe.yaml` when the recipe changes.

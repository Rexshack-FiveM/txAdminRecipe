# Recipe documentation

## Sources
| Resource | Source |
|---|---|
| mapmanager | citizenfx/cfx-server-data, pinned commit |
| oxmysql | latest overextended/oxmysql release |
| bob74_ipl | qbcore-fivem/bob74_ipl, `master` branch |
| rsg-core, rsg-character, rsg-inventory, rsg-voice, rsg-hud, rsg-phone, rsg-taxi, rsg-banking, rsg-admin | Rexshack-FiveM, `main` branch |
| server.cfg | Rexshack-FiveM/txAdminRecipe, `main` branch |

All Rexshack-FiveM repos must be public, with `fxmanifest.lua` at the repo root.

## Voice
`voice_internal` starts the voice server used by rsg-voice. See https://docs.fivem.net/docs/scripting-manual/voice/

## Updating
Push resource changes to `main`; new installs pick them up. Raise `version` in `recipe.yaml` when the recipe changes.

## Database
The recipe imports every table the framework uses, in this order: `rsg-core/sql/rsg-core.sql` (`rsg_characters`), `rsg-character/sql/rsg-character.sql` (`rsg_outfits`), `rsg-inventory/sql/rsg-inventory.sql` (`rsg_stashes`, `rsg_items`; the default items are added when rsg-inventory first starts), `rsg-phone/sql/rsg-phone.sql` (the `rsg_phone_*` tables), `rsg-banking/sql/rsg-banking.sql` (`rsg_banking_transactions`), `rsg-admin/sql/rsg-admin.sql` (`rsg_admin_bans`, `rsg_admin_logs`). rsg-hud, rsg-voice and rsg-taxi have no tables. The resources also create their tables on start, so the import is a safety net. When a resource gains a table, add its `sql` file and a `query_database` step here.

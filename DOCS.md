# Recipe documentation

## Sources
| Resource | Source |
|---|---|
| mapmanager | citizenfx/cfx-server-data, pinned commit |
| oxmysql | latest overextended/oxmysql release |
| rsg-core, rsg-character, rsg-inventory, rsg-voice, rsg-hud, rsg-phone, rsg-taxi, rsg-pizza, rsg-newspaper, rsg-forklift, rsg-armouredvan, rsg-medcourier, rsg-tow, rsg-salvage, rsg-garbage, rsg-medic, rsg-firefighter, rsg-mechanic, rsg-police, rsg-anpr, rsg-sirens, rsg-cctv, rsg-drone, rsg-droneshow, rsg-hunting, rsg-fishing, rsg-jobcentre, rsg-housing, rsg-realestate, rsg-doorlock, rsg-chat, rsg-nightclubs, rsg-stashhouse, rsg-storerobbery, rsg-streetdealer, rsg-drugs, rsg-outdoorweed, rsg-securityvan, rsg-cartheft, rsg-hotwire, rsg-vehicledamage, rsg-getaway, rsg-smuggling, rsg-races, rsg-carmeet, rsg-darts, rsg-golf, rsg-range, rsg-vending, rsg-storage, rsg-smoking, rsg-chopshop, rsg-weaponplant, rsg-importexport, rsg-gangs, rsg-puzzles, rsg-casinoheist, rsg-kortzheist, rsg-jewelheist, rsg-paletoheist, rsg-business, rsg-banking, rsg-economy, rsg-weather, rsg-admin, rsg-anticheat, rsg-dealership, rsg-garages, rsg-customs, rsg-carwash, rsg-weedshop, rsg-helitours, rsg-arcade, rsg-target, rsg-gizmo, rsg-fuel, rsg-screenshot, rsg-cayoperico, rsg-ipl | Rexshack-FiveM, `main` branch |
| server.cfg | Rexshack-FiveM/txAdminRecipe, `main` branch |

All Rexshack-FiveM repos must be public, with `fxmanifest.lua` at the repo root.

## Voice
`voice_internal` starts the voice server used by rsg-voice. See https://docs.fivem.net/docs/scripting-manual/voice/

## Updating
Push resource changes to `main`; new installs pick them up. Raise `version` in `recipe.yaml` when the recipe changes.

## Database
The recipe imports every table the framework uses, in this order: `rsg-core/sql/rsg-core.sql` (`rsg_characters`, `rsg_core_settings`, `rsg_start_money`, `rsg_deaths`), `rsg-character/sql/rsg-character.sql` (`rsg_outfits`, `rsg_face_presets`), `rsg-inventory/sql/rsg-inventory.sql` (`rsg_stashes`, `rsg_items`; the default items are added when rsg-inventory first starts), `rsg-phone/sql/rsg-phone.sql` (the `rsg_phone_*` tables), `rsg-banking/sql/rsg-banking.sql` (`rsg_banking_transactions`, `rsg_banking_accounts`, `rsg_banking_pending`, `rsg_banking_loans`, `rsg_banking_company`, `rsg_banking_company_log`, `rsg_banking_banks`, `rsg_banking_staff`, `rsg_banking_locations`), `rsg-economy/sql/rsg-economy.sql` (`rsg_economy_state`, `rsg_economy_demand`, `rsg_economy_ledger`, `rsg_economy_history`, `rsg_economy_auto`), `rsg-anticheat/sql/rsg-anticheat.sql` (`rsg_anticheat_log`, `rsg_anticheat_strikes`, `rsg_anticheat_shots`), `rsg-dealership/sql/rsg-dealership.sql` (`rsg_dealership_state`, `rsg_dealership_stock`, `rsg_dealership_imports`, `rsg_dealership_vehicles`), `rsg-housing/sql/rsg-housing.sql` (`rsg_housing_homes`, `rsg_housing_keys`, `rsg_housing_cars`, `rsg_housing_storage`, `rsg_housing_payouts`, `rsg_housing_visits`), `rsg-customs/sql/rsg-customs.sql` (`rsg_customs_vehicles`), `rsg-admin/sql/rsg-admin.sql` (`rsg_admin_bans`, `rsg_admin_logs`, `rsg_admin_locations`, `rsg_admin_history`, `rsg_admin_staff`, `rsg_admin_reports`, `rsg_admin_report_messages`), `rsg-casino/sql/rsg-casino.sql` (`rsg_casino_state`, `rsg_casino_wheel`, `rsg_casino_wheel_cars`), `rsg-reputation/sql/rsg-reputation.sql` (`rsg_reputation`, `rsg_reputation_log`), `rsg-business/sql/rsg-business.sql` (`rsg_business`, `rsg_business_staff`, `rsg_business_log`), `rsg-garbage/sql/rsg-garbage.sql` (`rsg_garbage_players`, `rsg_garbage_days`, `rsg_garbage_prizes`, `rsg_garbage_settings`), `rsg-streetdealer/sql/rsg-streetdealer.sql` (`rsg_streetdealer_sales`), `rsg-drugs/sql/rsg-drugs.sql` (`rsg_drugs_labs`, `rsg_drugs_keys`), `rsg-outdoorweed/sql/rsg-outdoorweed.sql` (`rsg_outdoorweed`), `rsg-police/sql/rsg-police.sql` (`rsg_police_records`, `rsg_police_jail`, `rsg_police_wanted`), `rsg-anpr/sql/rsg-anpr.sql` (the `rsg_anpr_*` tables), `rsg-doorlock/sql/rsg-doorlock.sql` (`rsg_doorlock_doors`), `rsg-chat/sql/rsg-chat.sql` (`rsg_chat_mutes`), `rsg-nightclubs/sql/rsg-nightclubs.sql` (`rsg_dj_stations`, `rsg_dj_playlists`, `rsg_dj_plays`, `rsg_nightclubs`, `rsg_nightclub_staff`, `rsg_nightclub_log`), `rsg-jobcentre/sql/rsg-jobcentre.sql` (the `rsg_jobcentre_*` tables), `rsg-hunting/sql/rsg-hunting.sql` (`rsg_hunting`), `rsg-fishing/sql/rsg-fishing.sql` (`rsg_fishing`, `rsg_fishing_records`), `rsg-weaponplant/sql/rsg-weaponplant.sql` (the `rsg_weaponplant*` tables), `rsg-importexport/sql/rsg-importexport.sql` (the `rsg_importexport*` tables), `rsg-carwash/sql/rsg-carwash.sql` (the `rsg_carwash*` tables), `rsg-weedshop/sql/rsg-weedshop.sql` (the `rsg_weedshop*` tables), `rsg-helitours/sql/rsg-helitours.sql` (the `rsg_helitours*` tables), `rsg-arcade/sql/rsg-arcade.sql` (the `rsg_arcade*` tables), `rsg-gangs/sql/rsg-gangs.sql` (the `rsg_gangs*` tables), `rsg-smuggling/sql/rsg-smuggling.sql` (`rsg_smuggling`), `rsg-races/sql/rsg-races.sql` (`rsg_races_records`), `rsg-sirens/sql/rsg-sirens.sql` (`rsg_sirens_settings`), `rsg-carmeet/sql/rsg-carmeet.sql` (`rsg_carmeet_members`, `rsg_carmeet_winners`), `rsg-cctv/sql/rsg-cctv.sql` (the `rsg_cctv_*` tables). rsg-hud, rsg-voice, rsg-taxi, rsg-pizza, rsg-newspaper, rsg-forklift, rsg-armouredvan, rsg-medcourier, rsg-tow, rsg-salvage, rsg-medic, rsg-firefighter, rsg-mechanic, rsg-drone, rsg-droneshow, rsg-stashhouse, rsg-storerobbery, rsg-securityvan, rsg-cartheft, rsg-getaway, rsg-chopshop, rsg-casinoheist, rsg-kortzheist, rsg-garages, rsg-weather, rsg-target, rsg-gizmo, rsg-cayoperico and rsg-ipl have no tables. The resources also create their tables on start, so the import is a safety net. When a resource gains a table, add its `sql` file and a `query_database` step here.

## Discord logs
All RSG resources log through rsg-core. In `server.cfg`, remove the `#` from `set rsg_webhook` and add your Discord webhook URL (use `set`, never `setr`). One URL covers everything; add `set rsg_webhook_<channel>` lines (core, character, inventory, voice, phone, taxi, pizza, newspaper, forklift, armouredvan, medcourier, tow, salvage, garbage, medic, deaths, firefighter, mechanic, police, sirens, anpr, jobcentre, housing, realestate, doorlock, chat, dj, drone, hunting, fishing, stashhouse, storerobbery, streetdealer, drugs, securityvan, cartheft, hotwire, getaway, smuggling, races, carmeet, darts, golf, range, vending, smoking, chopshop, weaponplant, importexport, gangs, garages, cctv, casinoheist, kortzheist, jewelheist, paletoheist, customs, carwash, business, banking, admin, weather) to split logs. Check with `/webhooktest`. See the rsg-core DOCS.md.

## rsg-hud 1.2.0
The recipe imports `rsg-hud/sql/rsg-hud.sql` (table `rsg_hud_settings`), and server.cfg sets `setr game_enableFlyThroughWindscreen true` for the seatbelt. Existing servers should add that line themselves.

## 1.47.0: car wash and dirty money
Adds rsg-carwash (after rsg-customs in server.cfg). Crimes pay dirty money from rsg-core 2.22.0 on; `Config.DirtyMoney.Enabled = false` there switches it off.

## 1.48.0: weed shop
Adds rsg-weedshop (after rsg-carwash in server.cfg).

## 1.49.0: helicopter tours
Adds rsg-helitours (after rsg-weedshop in server.cfg).

## 1.50.0: siren control
Adds rsg-sirens (after rsg-police in server.cfg).

## 1.51.0: armoured van and medicine courier jobs
Adds rsg-armouredvan and rsg-medcourier (after rsg-forklift in server.cfg).

## 1.52.0: weapon smuggling
Adds rsg-smuggling (after rsg-gangs in server.cfg) and its table.

## 1.53.0: hacking puzzles
Adds rsg-puzzles (before rsg-casinoheist in server.cfg). The heists use it.

## 1.54.0: races
Adds rsg-races (after rsg-smuggling in server.cfg) and its table.

## 1.55.0: number plate recognition
Adds rsg-anpr (after rsg-police in server.cfg) and its tables.

## 1.56.0: car meet
Adds rsg-carmeet (after rsg-races in server.cfg) and its tables.

## 1.57.0: locked street cars
Adds rsg-hotwire (after rsg-cartheft in server.cfg). It has no tables.

## 1.58.0: brightness of the emergency lights
rsg-sirens 1.1.0 has a table, `rsg_sirens_settings`. The recipe imports it.

## 1.59.0: realistic vehicle damage
Adds rsg-vehicledamage (after rsg-hotwire in server.cfg). It has no tables.

## 1.60.0: custom number plates
rsg-dealership 1.15.0 has a new table, `rsg_dealership_plates`. It is in the `sql/rsg-dealership.sql` that the recipe already imports.

## 1.61.0: death log
rsg-core 2.27.0 has a new table, `rsg_deaths`. It is in the `sql/rsg-core.sql` that the recipe already imports. server.cfg has a line for its own Discord channel, `rsg_webhook_deaths`.

## 1.62.0: darts
Adds rsg-darts (after rsg-carmeet in server.cfg). It has no tables.

## 1.63.0: golf
Adds rsg-golf (after rsg-darts in server.cfg). It has no tables.

## 1.64.0: vending machines
Adds rsg-vending (after rsg-golf in server.cfg). It has no tables.

## 1.65.0: storage units
Adds rsg-storage (after rsg-vending in server.cfg) with the tables `rsg_storage_units` and `rsg_storage_refunds`.

## 1.66.0: smoking
Adds rsg-smoking (after rsg-storage in server.cfg). It has no tables.

## 1.67.0: shooting range
Adds rsg-range (after rsg-golf in server.cfg) with the tables `rsg_range_players` and `rsg_range_scores`. The weapon licence of rsg-weaponplant 1.4.0 now needs the test at the range.

## 1.68.0: object gizmo
Adds rsg-gizmo (after rsg-target in server.cfg). It has no tables.

## 1.70.0: arcades
Adds rsg-arcade (after rsg-helitours in server.cfg) with the tables `rsg_arcade`, `rsg_arcade_team` and `rsg_arcade_log`.

## 1.71.0: outdoor weed
Adds rsg-outdoorweed (after rsg-drugs in server.cfg) with the table `rsg_outdoorweed`.

## 1.72.0: video doorbells
rsg-housing 1.4.0 adds the table `rsg_housing_visits`. It needs rsg-voice 1.5.0 and rsg-phone 1.24.0.

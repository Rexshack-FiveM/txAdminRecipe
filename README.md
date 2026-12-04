# RSG Framework

> **Platform: FiveM for GTA V Enhanced only.** You need the Enhanced server (Cfx Server, `cfx-server`), and players need GTA V Enhanced and the FiveM for GTA V Enhanced client. This is not built for FiveM Legacy. Enhanced is in early access, and the framework has not yet been tested on a live server.

A basic framework for FiveM for GTA V Enhanced: rsg-core, rsg-character and rsg-inventory. Requires oxmysql.

## Install with txAdmin
Download the server from the FiveM docs server download page, choosing the **FiveM for GTAV Enhanced** platform (not the Legacy FXServer files), then start `cfx-server` and open txAdmin. The recipe has not yet been tested on Enhanced.

Use a new, empty server data folder and database.

1. In txAdmin setup choose **Remote URL Template**.
2. Paste `https://raw.githubusercontent.com/Rexshack-RedM/rsg-framework/main/recipe.yaml`
3. Enter your license key and database details, then run the recipe.
4. Save and start the server.

The recipe installs the cfx base resources, the latest oxmysql, the three RSG resources, the database tables and server.cfg.

## Manual install
See the README.md and DOCS.md inside each resource.

## Support
- https://buymeacoffee.com/rexshack
- https://rexshack.tebex.store

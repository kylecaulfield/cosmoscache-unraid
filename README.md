# CosmosCache templates for Unraid

The three Unraid container templates for CosmosCache, and a small plugin
that puts them where Unraid's **Add Container** page finds them. No code of
the app, no image, no password: the images themselves are private and are
downloaded by the server from ghcr.io.

- `cosmoscache-db.xml`: the database (PostgreSQL 18). Add it first.
  Network Type: Custom : br0, with a fixed address of its own; it lets the
  app in from the app's fixed address only ("App address (IP)").
- `cosmoscache-solver.xml`: the plate solver (astrometry.net's solver, on
  your own server, so no photo is sent to astrometry.net). Add it second.
  Network Type: Custom : br0, with a fixed address of its own; it answers
  the app's fixed address only ("App address (IP)"), and only requests
  signed with "Plate solver secret". The first time it starts it downloads
  its star files (about 2.5 GB) into "Star files", and solves with the
  ones it has as soon as the first is checked.
- `cosmoscache.xml`: the web app. Network Type: Custom : br0, with a fixed
  address of its own; "Database address (IP)" is the database's and
  "Plate solver address (IP)" the solver's. It answers on port 3000 at its
  own address.
- `cosmoscache-templates.plg`: copies the three files above into
  `/boot/config/plugins/dockerMan/templates/cosmoscache/`, after checking
  each against its SHA-256. It runs no program, except `rm -f` on those
  three files when the plugin is removed.

**Install** (once, on Unraid's web page): Plugins → Install Plugin → paste

    https://raw.githubusercontent.com/kylecaulfield/cosmoscache-unraid/main/cosmoscache-templates.plg

→ Install. Choose three free addresses on your home network first, outside
the range your router hands out. Then Docker → Add Container → Template:
under "[ Default templates ]", **cosmoscache-db**, then
**cosmoscache-solver**, and after them **cosmoscache**. Plugins → Check
for Updates brings newer templates.

The templates come with **Repository** set to `latest`, the newest
version, so there is nothing to type there. The three containers must
always run the same version: to update, Docker → Check for Updates, then
update **cosmoscache-db** first, then **cosmoscache-solver**, and
**cosmoscache** straight after them. To hold a version still, put its tag
(for example `sha-abc1234`) in place of `latest` in all three containers.

The step-by-step guide is `docs/deploy-tower.md` in the CosmosCache
repository. These files are made there, in `deploy/unraid/`, and copied
here unchanged; do not edit them here.

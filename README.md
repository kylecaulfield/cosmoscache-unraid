# CosmosCache templates for Unraid

The two Unraid container templates for CosmosCache, and a small plugin that
puts them where Unraid's **Add Container** page finds them. No code of the
app, no image, no password: the images themselves are private and are
downloaded by the server from ghcr.io.

- `cosmoscache-db.xml`: the database (PostgreSQL 18). Add it first.
  Network Type: Custom : br0, with a fixed address of its own; it lets the
  app in from the app's fixed address only ("App address (IP)").
- `cosmoscache.xml`: the web app. Network Type: Custom : br0, with a fixed
  address of its own; "Database address (IP)" is the database's. It
  answers on port 3000 at its own address.
- `cosmoscache-templates.plg`: copies the two files above into
  `/boot/config/plugins/dockerMan/templates/cosmoscache/`, after checking
  each against its SHA-256. It runs no program, except `rm -f` on those two
  files when the plugin is removed.

**Install** (once, on Unraid's web page): Plugins → Install Plugin → paste

    https://raw.githubusercontent.com/kylecaulfield/cosmoscache-unraid/main/cosmoscache-templates.plg

→ Install. Choose two free addresses on your home network first, outside
the range your router hands out. Then Docker → Add Container → Template: under
"[ Default templates ]", **cosmoscache-db**, and after it **cosmoscache**.
Plugins → Check for Updates brings newer templates.

Both templates come with **Repository** set to `latest`, the newest
version, so there is nothing to type there. The two containers must always
run the same version: to update, Docker → Check for Updates, then update
**cosmoscache-db** first and **cosmoscache** straight after it. To hold a
version still, put its tag (for example `sha-abc1234`) in place of
`latest` in both containers.

The step-by-step guide is `docs/deploy-tower.md` in the CosmosCache
repository. These files are made there, in `deploy/unraid/`, and copied
here unchanged; do not edit them here.

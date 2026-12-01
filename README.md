# CosmosCache templates for Unraid

The two Unraid container templates for CosmosCache, and a small plugin that
puts them where Unraid's **Add Container** page finds them. No code of the
app, no image, no password: the images themselves are private and are
downloaded by the server from ghcr.io.

- `cosmoscache-db.xml`: the database (PostgreSQL 18). Add it first. It also
  holds the web port, because the app uses its network.
- `cosmoscache.xml`: the web app. Network Type: Container, cosmoscache-db.
- `cosmoscache-templates.plg`: copies the two files above into
  `/boot/config/plugins/dockerMan/templates/cosmoscache/`, after checking
  each against its SHA-256. It runs no program, except `rm -f` on those two
  files when the plugin is removed.

**Install** (once, on Unraid's web page): Plugins → Install Plugin → paste

    https://raw.githubusercontent.com/kylecaulfield/cosmoscache-unraid/main/cosmoscache-templates.plg

→ Install. Then Docker → Add Container → Template: under
"[ Default templates ]", **cosmoscache-db**, and after it **cosmoscache**.
Plugins → Check for Updates brings newer templates.

The step-by-step guide is `docs/deploy-tower.md` in the CosmosCache
repository. These files are made there, in `deploy/unraid/`, and copied
here unchanged; do not edit them here.

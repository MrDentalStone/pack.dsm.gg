# Installing DS: Skybound

A Minecraft 1.21.1 NeoForge modpack centered on the Skybreaker Beacon fight.
This pack **auto-updates every launch** — whenever the dev pushes a new
version, you get it next time you open the instance.

## Requirements

- **Java 21** (NeoForge 1.21.1 won't run on older Java). If you don't have
  it, download from https://adoptium.net/temurin/releases/?version=21
- **8–10 GB RAM** allocated to the instance (the pack is large)
- **Minecraft account** (Java Edition, any of the launchers below use your
  Mojang/Microsoft login)

---

## Option 1 — Prism Launcher (recommended)

Best auto-update experience, easiest install.

1. Install **Prism Launcher** from https://prismlauncher.org/ (free, open
   source, works on Windows/Mac/Linux)
2. Download **ds-skybound-prism.zip** (linked on the pack landing page)
3. In Prism: click **Add Instance** → **Import from zip** → select the zip
4. Double-click the new **DS: Skybound** instance to launch
5. First launch downloads ~12 GB of mods — be patient. Subsequent launches
   only fetch what changed.

That's it. Every future launch auto-syncs.

### Allocate RAM (Prism)

Right-click the instance → **Edit** → **Settings** → **Java** → tick
**Memory** → set Max to 8192–10240 MB.

---

## Option 2 — ATLauncher

Also supports packwiz URLs, a few more clicks.

1. Install **ATLauncher** from https://atlauncher.com/
2. Open **Accounts**, log in with your Microsoft account
3. Open **Packs** → **Add Pack** → paste the **pack.toml URL** (on the
   landing page)
4. Name the instance "DS: Skybound", click **Install**
5. Launch from the **Instances** tab

ATLauncher checks for pack updates on each launch too.

---

## Option 3 — Any launcher (manual bootstrap)

Works with MultiMC, the vanilla launcher (with Forge installer), or any
launcher that supports NeoForge 1.21.1 + custom mods.

1. Create a new instance with **Minecraft 1.21.1** + **NeoForge 21.1.222**
2. Open the instance's `mods/` folder
3. Download **packwiz-installer-bootstrap.jar** (linked on the landing
   page) and drop it in `mods/`
4. Add a **pre-launch command** that runs the bootstrap against the pack
   URL. In Prism/MultiMC that's:
   ```
   $INST_JAVA -jar packwiz-installer-bootstrap.jar <pack-url-from-landing-page>
   ```
   For other launchers you may need to run the bootstrap manually once
   per update:
   ```
   java -jar packwiz-installer-bootstrap.jar <pack-url>
   ```
5. Launch the instance

---

## Troubleshooting

**"Failed to download pack.toml"**
Check your internet connection; the pack URL might also be temporarily
down. Try again in a few minutes.

**"Unsupported Java version"**
Install Java 21 (Adoptium Temurin recommended, linked above). In Prism,
point the instance's Java path at the 21 binary under **Settings → Java**.

**Crash on launch / missing mod**
Let the bootstrap finish syncing (it can take a minute on first run).
If it still crashes, right-click the instance → **View logs** and share
the log file.

**The pack doesn't seem to update**
Make sure your launcher runs the pre-launch command every launch. In
Prism, double-check **Edit Instance → Settings → Custom Commands** has
the pre-launch line and **Override commands** is ticked.

**RAM / OOM crashes**
Bump the instance's max RAM to 10 GB if you have it. The pack is heavy —
6 GB is the floor, 8–10 GB is comfortable.

---

## What auto-updates, and what doesn't

**Auto-synced every launch:** mods, configs, kubejs scripts, resource
pack overrides, FTB Quests data, worldgen datapack.

**Not synced:** your saves, your options.txt (keybinds/video settings),
shader configs, screenshots, logs. These stay yours between updates.

If the dev adds a mod that needs a config reset, you'll see it in the
changelog.

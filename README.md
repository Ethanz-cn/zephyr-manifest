# zephyr-manifest

Central Zephyr workspace manifest (NCS-style layout): **one Zephyr checkout shared by multiple app repos**.

All versions are pinned in [west.yml](west.yml), currently: Zephyr **v4.5.1** + all modules
(default import; the babblesim/optional/testing groups stay excluded).

## Create a workspace (once per machine)

```bash
mkdir zephyr-workspace && cd zephyr-workspace
git clone <this-repo-url> manifest
west init -l manifest
west config update.depth 1        # shallow clone, saves bandwidth
west update
```

Then clone app repos side by side into the same directory:

```
zephyr-workspace/
├── manifest/        ← this repo (the single version-control point)
├── zephyr/          ← the one and only Zephyr checkout, shared by all apps
├── modules/
├── mcxn947_app/     ← app repo #1
└── .../             ← future apps
```

## Upgrading Zephyr

Edit the `revision` in `west.yml`, commit & push, then run `west update` in each workspace.

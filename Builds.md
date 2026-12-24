# Builds

Since 2026-12-18, `main` is the Paper 26.4.1 build.
The 1.21.8 build moved to the [`1.21.8`](https://github.com/kwangsoo-assemble/CHextension_CHFeatures/tree/1.21.8) branch.
The README is kept identical on both branches.

| | 26.4.1 (`main`) | 1.21.8 (`1.21.8` branch) |
|---|---|---|
| Version | `0.19.0+26.4.1` | `0.17.0` |
| Server API | `paper-api 26.4.1.build.72-alpha` | Paper API 1.21.8-R0.1-SNAPSHOT |
| CommandHelper | [CommandHelper quadaFork](https://github.com/kwangsoo-assemble/MCplugin_CommandHelper_quadaFork) `3.3.5.3` | CommandHelper 3.3.5-SNAPSHOT (letsbuild.net Jenkins build) |
| Java | 25 | 21+ (locally: Temurin 25) |
| Release tags | `v<version>+26.4.1`, "Latest" on `main` | `v<version>`, no suffix |

## What differs on 26.4.1

- It pairs with core `3.3.5.3`.
- General-purpose functions and events from the 1.21.8 build moved into the fork's 3.3.5.3 core.
  They were removed from the 26.4.1 build.

| 1.21.8 build | 26.4.1 core |
|---|---|
| `get_heightmap_highest_block_at` | `get_highest_block_at(…, heightmap)` |
| `chf_pcooldown`, `chf_set_pcooldown` | `pcooldown`, `set_pcooldown` |
| `chf_get/set_entity_data` | `get/set_entity_data` |
| `chf_heal` | `heal_entity` |
| `chf_get_tracked_by` | `get_tracked_by` |
| `chf_collision_top` | `get_collision_top` |
| `chf_play_hurt_animation` | `play_entity_effect(…, 'HURT')` |
| `get/set_trading_inventory` | `get/set_trading_inventory` (same name) |
| event `chf_block_destroy` | event `block_destroy` |

- Dialog text uses the fork's text rules.
  MiniMessage tags work, and `§` codes still work.

## Building the 26.4.1 build (`main`)

Install the fork's full jar as `com.sk89q:commandhelper:3.3.5.3:full`.
Then run `./mvnw package` with a Java 25 JDK.

## Building the 1.21.8 build (`1.21.8` branch)

The Maven Wrapper is included (`mvnw.cmd`), so no separate Maven install is needed.

### One-time setup: local jars

CommandHelper is not on a public Maven repository.
So the full jar from Jenkins has to be installed into the local Maven repository.
Put the downloaded jar in `libs/`.
It is not committed to this repository.

```
.\mvnw.cmd install:install-file "-Dfile=libs/commandhelper-3.3.5-SNAPSHOT-full.jar" "-DgroupId=com.sk89q" "-DartifactId=commandhelper" "-Dversion=3.3.5-SNAPSHOT" "-Dclassifier=full" "-Dpackaging=jar"
```

When updating the CH snapshot, download it again from the link below and rerun the command:
https://letsbuild.net/jenkins/job/CommandHelper/lastSuccessfulBuild/artifact/target/commandhelper-3.3.5-SNAPSHOT-full.jar

The FiguraFSB jar needs the same local install.
Copy the FSB project's build output into `libs/`.

```
.\mvnw.cmd install:install-file "-Dfile=libs/figura-fsb-0.1.6-spigot.jar" "-DgroupId=org.figuramc.figura" "-DartifactId=figura-fsb-spigot" "-Dversion=0.1.6" "-Dpackaging=jar"
```

The FiguraController integration (0.9.0+) is installed locally from the plugin repository (`../FiguraController`):

```
cd ../FiguraController && .\mvnw.cmd install
```

The Simple Voice Chat integration (0.17.0+) compiles against the plugin jar installed on the server (`voicechat-bukkit-<version>.jar`).
Copy it into `libs/` and install it locally.
It is not committed to this repository.

```
.\mvnw.cmd install:install-file "-Dfile=libs/voicechat-bukkit-2.6.21.jar" "-DgroupId=de.maxhenkel.voicechat" "-DartifactId=voicechat-bukkit" "-Dversion=2.6.21" "-Dpackaging=jar"
```

ModelEngine resolves automatically from its public repository (mvn.lumine.io).
Keep the FSB, MEG and Simple Voice Chat versions in line with the versions installed on the server.
Bump them in pom.xml when they change.

### Build

```
.\mvnw.cmd package
```

Output: `target/chfeatures-<version>.jar`.
Put it in the server's `plugins/CommandHelper/extensions/` and run `/reloadaliases`, or restart the server.

---
title: Profiles and configuration
hide:
    - toc
---

There's many ways to configure felix86. They have a specific hierarchy, from least to most specific.


| Order | What | Where | Loaded when privileged[^1] |
| :---: | :--- | :--- | :---: |
| 1 | Built-in defaults | `config.inc` | ✅ |
| 2 | Config file | `${FELIX86_CONFIG_PATH}` | ✅ |
| 3 | <nobr>`FELIX86_PROFILE=<name>`</nobr> | `~/.config/felix86/profiles/<name>.toml`, otherwise `${FELIX86_SYSTEM_PROFILES_PATH}/<name>.toml` | ❌ |
| 4 | Steam profile, system | `${FELIX86_SYSTEM_PROFILES_PATH}/steam/<appid>.toml` | ❌ |
| 5 | Steam profile, user | `~/.config/felix86/profiles/steam/<appid>.toml` | ❌ |
| 6 | Executable profiles, system | `${FELIX86_SYSTEM_PROFILES_PATH}/executables/*.toml` | ❌ |
| 7 | Executable profiles, user | `~/.config/felix86/profiles/executables/*.toml` | ❌ |
| 8 | Environment variables | `FELIX86_*` | Only `FELIX86_QUIET` and `FELIX86_LOG_FILE` |

[^1]: When running as root or in secure mode, only rows marked as ✅ are loaded.

If you used the installation script, `FELIX86_CONFIG_PATH` is at `/etc/opt/felix86/config.toml`, and `FELIX86_SYSTEM_PROFILES_PATH` is at `/opt/felix86/profiles`. Other package maintainers may choose to place these at different locations, such as `/etc/felix86/config.toml` and `/usr/share/felix86/profiles`.

The installation script will also install some default profiles, that help with performant emulation of some programs. For example, we generally don't want to enable TSO by default on current hardware as it is a huge performance killer, but our installation profile enables it for `idTechLauncher.exe` because it crashes without it and is a process we'd rather not crash so we can launch the actual game. On the other hand, the Doom Eternal game launched from the idTechLauncher doesn't need TSO, and doesn't inherit it.

You can change the config file with `sudo felix86 --set-config group.member=value`. For example, you can enable `reduced_precision` for everything with `sudo felix86 --set-config performance.reduced_precision=1`. You can see a full list of configurations in the [config.inc file](https://github.com/felix86-emu/felix86/blob/master/src/felix86/common/config.inc) in the repository.

## Steam profiles

You can make a Steam game load a specific felix86 profile.

Create a file in `~/.config/felix86/profiles/steam/<appid>.toml` where `<appid>` is replaced with the app id of the game.

The app id can be obtained by the Steam store URL of the game. For example, the game Overcooked 2 has the URL `https://store.steampowered.com/app/728880/Overcooked_2/`, so the app id is `728880`.

Inside this file you can set custom configurations. Let's say for example you want to enable TSO, thunking, and reduced precision mode for Overcooked 2.
You would run `vim ~/.config/felix86/profiles/steam/728880.toml` and write the following:
```
[General]
enabled_thunks = "vk,wl,glx"
[Performance]
always_tso = true
reduced_precision = 1
```

Note that you can also configure environment variables from inside guest programs. So for example, a Steam game can get configurations from its launch options:

![Steam launch options set to FELIX86_ALWAYS_TSO=1 %command%](https://felix86.com/images/steamCommands.png)

Steam **doesn't need to be restarted** after you change a profile, the game will pick it up the next time you run it. This way you can experiment with profiles without starting over.

## Executable profiles

For non-Steam games and other executables, you can use a toml file in `~/.config/felix86/profiles/executables`.

Let's say you want to enable some options for Celeste and TEKKEN 7 so that they are automatically applied when those executables run.

Create a file called `~/.config/felix86/profiles/executables/my_profiles.toml` and add the settings there. These profiles are parsed in alphabetical order, and the ones that are loaded last override the ones that are loaded first, if multiple profiles target the same executable.
```
["Celeste.bin.x86_64"]
General.enabled_thunks = "glx,vk,wl"
Performance.unsafe_flags = true

["TekkenGame-Win64-Shipping.exe"]
General.enabled_thunks = "glx,vk,wl"
Performance.unsafe_flags = true
Performance.unsafe_math = true
```

## Global profiles

There's also global profiles. Usage:
```
FELIX86_PROFILE=fast felix86 --shell
```

There's currently the following profiles:    

- `fastest` - Enables all optimizations, may break some games
- `fast` - Enables many optimizations, may break some games
- `strict` - Enables only safe optimizations and TSO
- `strictest` - Disables almost all optimizations
- `zink` - Enables Vulkan thunking and makes Mesa use Zink

Each of these profiles is a .toml file in `$HOME/.config/felix86/profiles`. Each profile is a partial or full version of the config file, with some configurations changed. You may create new profiles and pass them to `FELIX86_PROFILE` as a name (which will look relative to the profile directory) or as an absolute path.

## Mixing profiles

You can mix profile types. For example, let's say you want to enable `unsafe_flags` for a Steam game, but disable `unsafe_flags` for `MyHorribleWebAppHelper.exe` and enable `always_tso`.

You can create a Steam profile for the game that sets `unsafe_flags`, and an executable profile for `MyHorribleWebAppHelper.exe` that sets `unsafe_flags` to false and enables TSO. This way the game itself enjoys `unsafe_flags` and no TSO emulation, while the program that needs it can enable it for itself.
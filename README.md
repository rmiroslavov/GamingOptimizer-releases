# Gaming Optimizer

A Windows app that applies latency and performance settings for gaming, shows what it would change first, and can put
everything back. It can switch your laptop to full performance only while a game runs, close what gets in the way, and
measure whether it helped.

![Dashboard with spinning fans, temperatures, mode buttons and a history chart](images/dashboard.png)

*The Dashboard on a Legion 7, here with simulated readings.*

It needs Windows 10 or 11 (64-bit). Administrator rights are optional, [see below](#administrator-rights).

**[Download the latest stable version](https://github.com/rmiroslavov/GamingOptimizer-releases/releases/latest)**

This repository holds the downloads, the license and the place to [report problems](https://github.com/rmiroslavov/GamingOptimizer-releases/issues).
The source code is not public.

## Versions

| Channel | What it is |
| --- | --- |
| **Stable** | Tested versions, for everybody. This is what the app offers unless you choose otherwise |
| **Release candidate** | The next stable version a little earlier, marked *Pre-release*. It may still have bugs, and reports are welcome |

You choose the channel in the app under **Settings**. It looks for updates only when you click **Check for Updates**. With
release candidates turned on you also get the stable version as soon as it is out. Both use the same installation and the
same settings.

## Using it

1. Download `GamingOptimizer-<version>-setup.exe` from [Releases](https://github.com/rmiroslavov/GamingOptimizer-releases/releases) and
   run it, or take the `-portable.exe`, which needs no installation. Neither is code-signed, so Windows SmartScreen will
   warn about them. You can compare a file with its published `.sha256`.
2. On the **Optimize** page, turn on **Dry run** and click **Run Optimizer** to see what would change.
3. Turn Dry run off and run it again.
4. **Undo** puts back the original value of every setting the app has changed.

| Module | What it does |
| --- | --- |
| Power Plan | Ultimate Performance plan, no sleep while plugged in |
| GPU Optimization | Maximum performance for your games in the NVIDIA driver, no deep power saving on AMD |
| Windows Game Mode | Game Mode on, Game Bar and background recording off |
| HAGS | Hardware-accelerated GPU scheduling, on or off to suit the GPU |
| Multi-Monitor | Reports displays below their maximum refresh rate or at mixed rates |
| Standby Memory | Clears cached memory once |
| PnP Docking | Restarts the Thunderbolt/USB4 controller. Off by default |
| Network | Nagle's algorithm and adapter power saving off |
| CPU | No core parking, aggressive boost, high priority for Overwatch |
| Games | VSync, FPS cap, Reflex and graphics card for each installed game |
| Miscellaneous | Mouse acceleration and SysMain off, indexing at idle priority |
| Fans & Thermal | Thermal mode of gaming laptops |

### Administrator rights

| Works without | Needs them |
| --- | --- |
| Dashboard, reports, game detection, locked keys | Max Fans and the laptop's own thermal modes |
| Closing your own apps, full refresh rate, game settings | Stopping services, most modules on the Optimize page |
| Quiet, Balanced, Performance through Windows | Measuring, the graphics card switch, installing updates |

You choose on the Settings page whether the app asks for them at the start. **Start with Windows** gives the rights without
asking only to the installed app: its folder is protected, while any program could replace a portable file.

### Games

| Settings | Games |
| --- | --- |
| Fullscreen, VSync, FPS cap, Reflex | Overwatch 2, Counter-Strike 2, Marvel Rivals |
| Fullscreen, VSync, FPS cap | Dota 2, Fortnite, PUBG |
| Fullscreen, VSync | VALORANT, League of Legends, Apex Legends |
| Graphics card only | Path of Exile 2, GTA V, Rust, Rainbow Six Siege, Rocket League, Warframe, Elden Ring, Helldivers 2, World of Warcraft, Diablo IV |

The file formats of Overwatch 2, Counter-Strike 2, Marvel Rivals, VALORANT and Apex Legends were checked against real
files, those of the others against published examples. A setting the game does not have in its file is never added.

### Laptops

| Brand | Support |
| --- | --- |
| Lenovo Legion, LOQ | Quiet, Balanced, Performance, Max Fans, custom fan curve, live fan speed. Graphics card switch, not confirmed on a real laptop yet |
| ASUS ROG/TUF, Dell Alienware/G series, Acer Predator/Nitro | Quiet, Balanced, Performance. Not confirmed on real laptops yet |
| Every other laptop | Quiet, Balanced, Performance through the Windows power mode |

The Dashboard works everywhere. Fan speeds appear on Lenovo Legion, Dell Alienware/G series and Acer Predator/Nitro, and
for graphics cards whose driver reports them.

### Automatic game mode

It watches which program is in front, the way Task Manager does, and never touches the game. It recognizes games by, in
this order: your own list, a built-in list, the folders of your installed games, and Windows' own list of games.

While the game is in front, keys can be locked that would throw you out of it: the Windows key, Alt+Tab, Alt+F4, the
shortcut for Sticky Keys, switching the keyboard language, or combinations of your own. This uses the keyboard hook that
[Microsoft describes for games](https://learn.microsoft.com/en-us/windows/win32/dxtecharts/disabling-shortcut-keys-in-games).
It looks only for these keys and stores nothing you type.

Each game can have settings of its own. While game mode is on, the app also notes temperatures, load, fans and what else is
running, and turns that into a report when the game ends.

### Background apps

![List of programs with their use of processor, graphics card and memory, and suggestions what to close](images/background-apps.png)

Shows what every program really uses, and suggests closing the ones that cost something. A program that does nothing costs
no frames, so it is not suggested. You decide what happens to each program when a game starts:

- **Close** closes it and opens it again after the game. Browsers come back with their tabs.
- **Keep** leaves it open. Under **My lists**, a switch closes everything that is not marked this way.

Programs are closed the way Windows does it when you sign out: each one is asked first and can refuse, for example because
of unsaved work. Windows, antivirus, anti-cheat, the game and its launcher are never touched.

### Good to know

- Undo does not cover the fan mode, cleared memory, the DNS cache, or changes made by version 1.0.
- NVIDIA settings can only be changed while the NVIDIA GPU is switched on.
- Measuring works for DirectX games. Vulkan and OpenGL games may not show up.
- Sign in to Windows with the account you play with. If you approve the administrator prompt with a different account,
  per-user settings go to that account instead.
- Settings, logs and backups are in `%LOCALAPPDATA%\GamingOptimizer`. The app sends no data. It contacts GitHub only
  when you click **Check for Updates** or install one.

## Support the project

Gaming Optimizer is free, and every function works without paying. If it helps you, you can support its development:

**[Donate on Ko-fi](https://ko-fi.com/rmiroslavov)** by card or PayPal. You do not need an account there.

Reports about how it works on your laptop help just as much.

## License

Free to use, see [LICENSE.txt](LICENSE.txt). Parts made by others are listed in [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).

This app is not connected with or endorsed by Lenovo, ASUS, Dell, Acer, HP, NVIDIA, AMD, Intel, Microsoft or the makers of the
games it mentions. All names belong to their owners.

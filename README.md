English | [简体中文](README.zh-CN.md)

# WorkBuddy Desktop Pet · WorkBuddy 桌面搭子

![WorkBuddy Desktop Pet promotional poster: 薄荷星伴 and 蓝色小鱼 keeping you company at work](docs/images/workbuddy-poster.png)

Turn WorkBuddy's work progress into companionship you can see on your desktop.

A desktop pet made specifically for WorkBuddy on **Windows 10 / 11 x64**: it keeps you company while a task is running, reminds you when it finishes, and blinks, waves, and eats snacks when idle. Use the session capsule to view tasks, points, and local usage, or jump back to a WorkBuddy conversation with one click.

[Download the latest Windows version](https://github.com/Yujianrx/workbuddy-desktop-pet/releases/latest) · [Installation and connection](#installation-and-first-connection) · [Usage guide](#how-to-use) · [FAQ](#faq) · [Custom characters](docs/materials.md)

<p align="center">
  <img src="src/workbuddy_pet/assets/default_pet/actions/click_wave.gif" width="260" alt="Full waving animation of 薄荷星伴: raises a hand, waves, and lowers the arm">
</p>
<p align="center"><strong>薄荷星伴 · Works along with your tasks, and responds to your clicks</strong></p>

## An animated desktop companion

| Idle · natural blinking | Working · sitting at a computer | Leisure · using a phone |
| :---: | :---: | :---: |
| <img src="src/workbuddy_pet/assets/default_pet/actions/idle.gif" width="220" alt="GIF of 薄荷星伴 blinking while idle"> | <img src="src/workbuddy_pet/assets/default_pet/actions/working.gif" width="220" alt="GIF of 薄荷星伴 sitting at a computer working"> | <img src="src/workbuddy_pet/assets/default_pet/actions/leisure_phone.gif" width="220" alt="GIF of 薄荷星伴 sitting and using a phone"> |

All of the above directly reference the original GIFs built into the program and show the character's animations; they are **not screen recordings of real task linkage with WorkBuddy**. The default set is 薄荷星伴 **2.0.0**, with **16 transparent 720×720 GIFs** in total, including idle, 6 other task states, 4 click interactions, 4 leisure animations, and head scratching. Every animation has 16 frames, keeping the author's original frames and timing; idle is 4.61 seconds, and the others are 2.25–3.16 seconds.

### New set: 蓝色小鱼

<img src="src/workbuddy_pet/assets/blue_fish/actions/click_wave.gif" width="220" alt="GIF of 蓝色小鱼 waving">
<img src="src/workbuddy_pet/assets/blue_fish/actions/working.gif" width="220" alt="GIF of 蓝色小鱼 working">

蓝色小鱼 is currently at 1.0.1, with a complete set of 16 transparent 720×720 GIFs of 16 frames each, including eating 酸菜鱼 (pickled cabbage fish). Thinking uses the hand-and-gaze version updated by the user (3.06 seconds), and the other animations are 2.72 seconds. The character page can switch between all built-in sets; updates keep the current character selection. The new set was provided by the user and authorized for release with this project; the original package does not declare a general redistribution license. See the [蓝色小鱼 asset notice](licenses/blue-fish/NOTICE.txt).

### New set: 白发龙角女仆

<img src="src/workbuddy_pet/assets/dragon_maid/actions/idle.gif" width="220" alt="GIF of 白发龙角女仆 sitting cross-legged while idle">
<img src="src/workbuddy_pet/assets/dragon_maid/actions/idle_bow.gif" width="220" alt="GIF of 白发龙角女仆 bowing">

The third built-in character is currently at 1.0.1: 20 animation identifiers, 30 frames each, fully preserving the transparent 720×720 GIFs provided by the user. At the user's choice, sitting cross-legged is the base idle, and thinking is reused for working; when idle, it also randomly sleeps, bows, scratches its head, and plays leisure animations. Updates keep existing characters, which can be switched in the right-click “角色” menu. The assets were authorized by the user for release with this project; other uses require separate authorization. See the [asset attribution](src/workbuddy_pet/assets/dragon_maid/ATTRIBUTION.md).

Starting from v0.7.2, 龙女 uses dedicated lift and put-down animations: a short press still triggers waving and other interactions, dragging lifts her up, she stays suspended while held, and she is put down when released; releasing early transitions from the corresponding pose. Other characters keep the original drag effect.

<img src="src/workbuddy_pet/assets/dragon_maid/actions/drag_lift.gif" width="200" alt="龙女 lift animation">
<img src="src/workbuddy_pet/assets/dragon_maid/actions/drag_drop.gif" width="200" alt="龙女 put-down animation">

### A clearer desktop tool interface

| Gray and white | White and blue | Red and white |
| :---: | :---: | :---: |
| ![Gray and white window](docs/images/window-gray-v0.7.1.png) | ![White and blue window](docs/images/window-blue-v0.7.1.png) | ![Red and white window](docs/images/window-red-v0.7.1.png) |

The native interface uses demo data. The window always shows the current task, remaining points, today's usage, and the local trend for the last 7 days; the two buttons in the top right switch back to the capsule and open the full dashboard respectively. The dashboard keeps four pages, “概览、用量、角色、设置”, and returns to the selected mode when closed. Right-click “外观” or the settings page lets you choose gray and white, white and blue, or red and white, and independently enable a transparent capsule background; point numbers are shown in bold.

The design references [Emil Kowalski's design engineering guide](https://github.com/emilkowalski/skills/tree/main/skills/emil-design-eng) and [Sonner](https://github.com/emilkowalski/sonner), and is implemented independently with PySide6. Frequent navigation and keyboard actions respond instantly; expanding the dashboard with the mouse uses a short fade-in and respects the Windows system animation settings.

The current stable release is **v0.7.3**, and the animations are built into the program, so no separate asset pack needs to be downloaded. See the [release notes](docs/releases/v0.7.3.md) and [all releases](https://github.com/Yujianrx/workbuddy-desktop-pet/releases).

## Features

| Capability | What you can do |
| --- | --- |
| Task status companionship | Shows idle, thinking, running tools, waiting for reply, waiting for confirmation, completed, and failed; summarizes multiple sessions and prioritizes tasks that need attention. |
| Click and idle interactions | Left click cycles through waving, making a heart, being shy, and being surprised; after 18–40 seconds of inactivity, it randomly picks from the leisure/idle animations supported by the current character, avoiding immediate repeats; this includes sleeping and bowing for the new characters. Important task alerts take priority. |
| Capsule, persistent window, and dashboard | Choose a compact capsule or a small persistent window as needed, and open the full dashboard with one click; supports dragging, position memory, three color schemes, and a transparent capsule background. |
| Points and model statistics | Separately shows the account's remaining points queried with authorization, today's local usage, and local model usage records for all time / 7 days / 30 days. |
| Manual check-in | After separate authorization, click the check-in button to claim; the background only checks the status, does not claim automatically, and does not submit again if already checked in. |
| Direct session access | Click a session name or the chat entry to open the corresponding WorkBuddy conversation; if there is no current session, the main program is opened. |
| Independent always-on-top and fullscreen hiding | Set always-on-top separately for the pet and the capsule/window; when a fullscreen game or fullscreen app runs in the foreground, they hide together and restore automatically after exit. |
| Five display modes | Pet + capsule, pet + window, pet + points, capsule only, window only; decoding stops when the character is hidden, and settings are kept after restart. |
| Custom characters | Import a ZIP or folder, preview by animation, enable, and delete; supports PNG/APNG, GIF, and WebP, and can export a copy of the complete built-in set. |
| Update and connection management | First-connection guide, integration diagnostics, optional start on login; official releases support checking for updates, verifying downloads, installing and restarting, and rolling back on failure. |

**Integration scope:** The main task start, tool call, and completion events have been verified on WorkBuddy 5.9.2; the player and status logic support these states, but this does not mean that every WorkBuddy version emits the corresponding events. See the [compatibility record](docs/compatibility.md) for details.

## Requirements

| Item | Requirement |
| --- | --- |
| Operating system | Windows 10 / 11, x64; verified on Windows 10 22H2, and Windows 10 22H2 or later is recommended. No macOS, Linux, or ARM64 packages are provided at present. |
| WorkBuddy | Actual task linkage requires WorkBuddy to be installed and logged in on the same computer; the current integration verification is mainly based on 5.9.2. |
| Program installer | No Python installation needed; the program, `_internal`, and license files in the extracted directory must be kept complete. |
| Running from source | Python 3.12+, depending on PySide6 Essentials and Pillow; Python 3.12 and the repository's locked dependencies are recommended. |
| Network | The default character and local interface need no extra downloads; GitHub updates, WorkBuddy account queries, and check-in require the corresponding services to be available. |

## Installation and first connection

1. Open the [latest release page](https://github.com/Yujianrx/workbuddy-desktop-pet/releases/latest) and download `workbuddy-desktop-pet-0.7.3-windows-x64-setup.exe`.
2. Run the Chinese installation wizard, which by default installs only to the current user's program directory and does not need administrator rights. On first installation, the same page confirms WorkBuddy integration, points queries, manual check-in, and optional auto-start.
3. Start the pet after installation. Users who already use the pet automatically keep their original character, assets, and authorizations; for the first connection, install and log in to WorkBuddy first. If it is not detected or the connection fails, the settings page provides a reconnect option.
4. **Create a new task** in WorkBuddy to verify the status changes; old sessions may not have loaded the plugin yet. If there are still no events, save your work and reopen WorkBuddy. Login and task approvals are still done in WorkBuddy.

A `windows-x64.zip` portable package is also provided: extract it completely to a fixed, writable directory, run the `WorkBuddyDesktopPet.exe` inside, and complete authorization in the first-launch guide. The source ZIP does not contain a directly runnable Windows program.

Auto-start on login is off by default on first installation. The installer is not code-signed; you can verify file integrity with the `SHA256SUMS.txt` on the same release page. See the [Windows usage and build documentation](docs/releasing.md) for more steps.

Existing users can click “检查更新” in settings. By default, the program checks for official releases after startup and every 6 hours, updates after user confirmation, and keeps personal settings, authorization switches, and external characters. v0.5.1 and earlier have no updater, so the current version must be installed manually the first time. If downloads are slow or an update fails, you can also install manually from the release page; see the [update and rollback guide](docs/updating.md).

## How to use

| Action | Result |
| --- | --- |
| Left-click the character | Shows a short response line and plays waving / making a heart / being shy / being surprised in turn; important task alerts take priority. |
| Drag the character or capsule | Moves the pet or the card group; the capsule can be dragged independently when the character is hidden; 龙女 plays dedicated lift / put-down animations when dragged. |
| Click the session capsule | Opens the overview of the unified dashboard directly to view sessions, remaining points, and today's usage. |
| Click a session name | Returns to the corresponding WorkBuddy conversation, or launches the main program if there is no current session. |
| Right-click the character or capsule | Opens WorkBuddy, data dashboard, character, display, settings, or quit. |
| “角色” submenu | Switches directly between built-in or imported characters, or goes to the character page to manage assets. |
| “显示” submenu | Choose pet + capsule, pet + window, pet + points, capsule only, or window only; the five options are mutually exclusive; below, you can separately toggle always-on-top for the pet, always-on-top for the capsule/window, and automatic hiding in fullscreen. |
| “×” at the top right of the dashboard, or Esc | Returns to the selected window or capsule mode, keeping the character's visibility. |
| Two buttons at the top right of the window | “−” switches back to the capsule; the dashboard button opens the full dashboard. The window does not collapse automatically when idle. |
| “外观” submenu | Choose gray and white, white and blue, or red and white, or toggle the transparent capsule background; applied and saved immediately. |
| “保存” at the top of the settings page | Applies changes and shows the result on the button, and remains usable while scrolling the page. |
| “重置位置” in settings | Returns to the bottom right of the main screen, keeping the current character/card mode. |

The round shortcut button on the left can be set to check-in, the WorkBuddy website, a custom HTTP(S) page, or refresh. Check-in and balance are authorized separately; claiming a check-in is triggered only when you click, and a timeout does not automatically retry the claim.

### Characters and assets

Open the “角色” page of the dashboard, choose 薄荷星伴, 蓝色小鱼, or 白发龙角女仆, preview the animations, and click “启用角色”. You can also switch directly through the right-click “角色” menu; exporting the current built-in set keeps the original GIFs and the attribution list.

Custom assets enter the local character library through “导入 ZIP／导入文件夹”, and are previewed and enabled after validation; the original files are not modified. Older `schema=1/2` remains compatible; complete long animations use `schema=3`, which provides 15 required animations and can optionally add head scratching, sleeping, and bowing (the last two require schema 3 and program version 0.7.0 or later). See the [asset specification](docs/materials.md) and [JSON Schema](docs/pet-pack.schema.json) for size, frame count, frame duration, and transparency requirements.

The program currently includes three complete animation sets, 薄荷星伴, 蓝色小鱼, and 白发龙角女仆, and no longer provides the old part-based animations or robot asset templates. Externally imported characters can still be used, and normal program updates do not forcibly clear the user's character library. The app, taskbar, and tray keep a separate blue little buddy icon, and switching characters does not change the app icon.

## Data and permissions

- **Task events:** The Hook saves only the event type, time, session identifier, and the necessary tool category, and does not collect prompts, tool parameters, file contents, or conversation content.
- **Local usage:** Calculated from WorkBuddy records readable on the local machine, and cannot be treated as a complete account bill; unknown models and missing times are clearly labeled, and context length is not accumulated as token usage.
- **Account features:** Balance and check-in require separate authorization and go through WorkBuddy's local relay; the connection ticket is used only for the local handshake, is not uploaded, and is not written to the pet's logs. Approvals and chat are done by the user in WorkBuddy.
- **Storage location:** The default data directory is `%LOCALAPPDATA%/WorkBuddyDesktopPet`, including settings, imported characters, events, and backups; `--root` can specify a separate directory.

## FAQ

### No task changes after startup, or it always shows disconnected?

First confirm that WorkBuddy is logged in, the program path in settings is correct, and the initial plugin binding is complete. Then create a new task to verify; if an old session has not loaded the plugin, save your work and restart WorkBuddy. Integration diagnostics can be viewed in settings; users running from source can also run `python launch.py --diagnose`. Showing “演示” means synthetic events are being used, and does not mean it is connected.

### Will the pet block the screen during games or fullscreen?

“全屏时自动收起” is on by default: foreground exclusive fullscreen, borderless fullscreen games, and fullscreen apps hide the pet, capsule, and window together, and restore the original display mode after exit; a manually hidden character is not shown again. Normal maximization and normal windowed games do not trigger it; it does not guess based on game process names. It can be turned off in the right-click “显示” menu or on the settings page, where you can also separately set whether the pet and the capsule/window are always on top.

The capsule's session area was reduced from 200 to 150 logical pixels; long titles are truncated and keep the full tooltip on hover, and points continue to be shown in full and in bold.

### Only the capsule or card is visible, and the character is gone?

Right-click the capsule or window, and in “显示” choose “桌宠＋胶囊”, “桌宠＋窗口”, or “桌宠＋积分”. “仅胶囊” and “仅窗口” keep the character hidden. If the position is off, use “重置位置” in settings; the window's “−” switches back to the capsule without changing the character's visibility.

### Why does it show “积分未启用” or “积分待同步”?

The former requires separately authorizing balance queries in settings; the latter means the local WorkBuddy account relay is not yet available or the query failed. After confirming login and connection, click refresh. The program does not infer the balance from local usage, so it will not replace query results with estimated numbers.

### Will it check in automatically or approve tasks automatically?

No. Check-in is off by default; after authorization, the background only checks the status, and claiming requires a click; authorizing the balance does not automatically turn on check-in. Task approvals are still done in WorkBuddy.

### Why does clicking chat open WorkBuddy?

This is the current design of the chat entry: it goes directly to the WorkBuddy conversation. The pet has no built-in chat input box or independent model calls, and you do not need to enter a model API key in the pet.

### After an update it is still the old character, or GIF import fails?

Updates keep the selected external character; re-enable “薄荷星伴 · 内置完整动作” on the assets page. The new default pack contains original frame durations of 70–380 ms and requires v0.6.4 or later; older programs may reject the import because the duration exceeds the limit. For custom packs, check the manifest, number of animations, transparent background, and [format limits](docs/materials.md).

### What if downloading, updating, or starting the program fails?

Download again from this repository's official release page and verify it, extract it completely, and do not run a copied exe on its own. Automatic updates require the installation directory to be writable; network failures can be retried manually. Keep `_internal`, the update helper, and the license files. Older Windows versions may lack compatible system components; see the [Windows notes](docs/releasing.md) for details. Turning off system security protection is not recommended as a way to solve problems.

### How do I uninstall?

The installed version can be uninstalled from Windows “已安装的应用”; this automatically removes the integration and auto-start owned by this installation and keeps user settings and the character library. For the portable version, use “移除接入” in settings, turn off auto-start first if it is enabled, then quit the pet and delete the extracted directory. Removing the integration only handles this project's configuration; conflicts caused by later user changes are not forcibly overwritten. The default user data directory is kept separately, and you can back it up or clean it up yourself as needed. Rollback directories from older programs can be kept for recovery; see the [update guide](docs/updating.md).

## Running from source and building

Use Python 3.12 on Windows, go to the repository directory, and run:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements-dev.lock

# Preview with a separate demo data directory; does not represent real WorkBuddy linkage
.\.venv\Scripts\python.exe launch.py --demo --root .\work\demo

# Normal start; follow the guide to connect WorkBuddy
.\.venv\Scripts\python.exe launch.py
```

Tests and Windows packaging:

```powershell
.\.venv\Scripts\python.exe -m pytest -q
.\.venv\Scripts\python.exe tools\build_windows.py --work C:/wb-pet-build
.\.venv\Scripts\python.exe tools\verify_package.py --scratch C:/wb-pet-smoke
```

Build output is in `dist/`. When v0.6.4 was released, it passed 171 regression tests, frozen program verification, and Windows CI, and all 16 animations completed at least three rounds of native playback checks at 100% / 150% scaling; for later status, see [GitHub Actions](https://github.com/Yujianrx/workbuddy-desktop-pet/actions) and the [compatibility record](docs/compatibility.md).

## Project structure

```text
workbuddy-desktop-pet/
├─ launch.py                     # Program entry
├─ src/workbuddy_pet/
│  ├─ cli.py                     # Command-line dispatch, Hook collection, and diagnostics
│  ├─ app.py                     # App coordination, task and interface linkage
│  ├─ events.py / spool.py       # Event normalization and local queue
│  ├─ state.py                   # Multi-session status summary and alert deduplication
│  ├─ integration.py             # Install and remove the WorkBuddy local plugin
│  ├─ local_data.py              # Local model and usage statistics
│  ├─ balance.py / checkin.py    # Separately authorized balance and check-in features
│  ├─ workbuddy_relay.py          # WorkBuddy local relay
│  ├─ materials.py / builtin.py  # Character validation, character library, and default set
│  ├─ assets/default_pet/        # 薄荷星伴 manifest and 16 GIFs
│  ├─ assets/blue_fish/          # 蓝色小鱼 complete animations
│  ├─ assets/dragon_maid/        # 白发龙角女仆 complete animations
│  ├─ ui/                       # Character, cards, assets, settings, and background animation playback
│  └─ update.py / update_install.ps1  # Verified updates and Windows install rollback
├─ tests/                       # Synthetic data and feature regression
├─ installer/                   # Chinese installer wizard for the current user
├─ tools/                       # Windows build, frozen verification, asset validation
├─ docs/                        # Usage, assets, compatibility, versions, and design records
├─ LICENSE                      # Program code is MIT, does not include character assets
├─ licenses/                    # Character attribution and dependency licenses
├─ requirements-dev.lock        # Locked development and build dependencies
└─ pyproject.toml               # Package metadata and runtime dependencies
```

## Documentation and feedback

[Installation and building](docs/releasing.md) · [Updates and rollback](docs/updating.md) · [Asset creation](docs/materials.md) · [Compatibility and tested scope](docs/compatibility.md) · [Project context](docs/project-context.md) · [Report an issue](https://github.com/Yujianrx/workbuddy-desktop-pet/issues)

When reporting an issue, please include the Windows version, WorkBuddy version, pet version, steps to reproduce, and redacted screenshots. Please do not upload real sessions, account tickets, API keys, or the complete personal data directory.

## Character attribution and project notes

The program code is under the [MIT License](LICENSE), copyright 2026 Yujianrx. This MIT license applies only to the program code, not to the character images and animations.

The original author of the default character “薄荷星伴” is **Buddy娘**, under [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/). The animations in this version were created and provided by the user; the original bytes and timing of the built-in GIFs are preserved, and the license and change notes are in [NOTICE](NOTICE.md) and the [character attribution](licenses/mint-orbit/NOTICE.txt).

蓝色小鱼 and 白发龙角女仆 were authorized by the user for release with the program in this project. The original packages have no general redistribution license, and these images cannot be taken separately for use in other projects; other uses require separate authorization. See the [蓝色小鱼 asset notice](licenses/blue-fish/NOTICE.txt) and the [龙女 attribution](src/workbuddy_pet/assets/dragon_maid/ATTRIBUTION.md).

Dependencies such as PySide6 and Pillow are distributed under their own licenses, and the corresponding notices are kept with the package.

This project is an independent community project and is not affiliated with or endorsed by Tencent or WorkBuddy. See the [project notice](NOTICE.md) for asset sources and dependency licenses.

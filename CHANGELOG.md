# Changelog

## 2027.01.02

### The terminal has a margin

- **What Changed:** for a new user the terminal (Alacritty) starts with room around the text. Without it, round window corners cut into the first letters.
  An Alacritty config that is already there is not changed.
- **Technical Details:** `alacritty-colours.sh` writes `[window] padding = { x = 24, y = 20 }` into the config it makes at the first login.
- **Files Modified:** `scripts/alacritty-colours.sh`, `CHANGELOG.md`

## 2026.12.28

### The first login works again with DMS 2.2

- **The first login works again with DMS 2.2.** `firstrun-wallpaper.sh` waited for a program called `qs`, which DMS 2.2 replaced with its own runtime
  (`dms qs -p …`). It gave up after 60 seconds, without a message, so a new install got no Kiro wallpaper, no colours from it and no
  screen-off after 15 minutes, and the Premium Welcome page came after 70 seconds. Both names are recognised now.
- **The screens stay on in the live session:** the 15-minute screen-off is only set on an installed system, so a slow install never goes dark.
- **Your own wallpaper stays:** on an install that missed this step, a wallpaper you chose since is kept.
- Tested on picard with a brand-new user: wallpaper and colours after 9 seconds, the Welcome page after 17.
- **Files Modified:** `scripts/firstrun-wallpaper.sh`, `CHANGELOG.md`

### Caps Lock as Compose works again with a layout from the installer

- **What Changed:** with a keyboard layout picked in the installer, Caps Lock was no longer the Compose key, and both Ctrl keys no longer switched
  between two layouts. Both work again after the next login.
- **Technical Details:** niri replaces the whole `xkb` block of an earlier include, and `keyboard.kdl` held only the layout. It now repeats
  Kiro's `options`; the session wrapper adds them to an existing `keyboard.kdl` that is still exactly as Kiro wrote it.
- **Files Modified:** `usr/bin/kiro-niri-dms-session`, `usr/share/kiro-niri-dms/loader.kdl`, `scripts/keyboard-from-installer.sh`

### The shortcut overview shows new keys

- **What Changed:** Super + Ctrl + S now lists keys that came with an update. The keys themselves already worked, but the overview kept showing
  the old list for people who already used this edition.
- **Technical Details:** the overview reads `keybindings.txt` in the user's folder; the session wrapper now refreshes an unedited copy at login,
  as it did for `scripts/*.sh`. The recipe adds its versions to `shipped-hashes.txt`.
- **Files Modified:** `usr/bin/kiro-niri-dms-session`, `CHANGELOG.md`; recipe `PKGBUILD`

## 2026.12.26

### Super + Ctrl + Shift + V: Virtual Machine Tweak Tool

- **What Changed:** Super + Ctrl + Shift + V opens the Virtual Machine Tweak Tool (Erik), next to G for the Gaming Tweak Tool, the same key on every Kiro
  desktop. With Virtual Machine Tweak Tool Premium installed it opens Premium.
- **Technical Details:** the key was free here. New users get it; existing users keep their own configuration.
- **Files Modified:** `keybinds.kdl`, `keybindings.txt`, `CHANGELOG.md`

## 2026.12.21

### What Changed
- **Super+Ctrl+Space opens the Variety wallpaper selector**, the same key as on ohmychadwm, every X11 TWM
  and the full desktops (Erik: "should be on all wayland"). Alt+W no longer opens it: Super+Ctrl+Space is the
  only selector key now. Ctrl+Alt+W (fastfetch-tweak-tool) is unchanged.
- `niri validate` passes.

### Files Modified
- `etc/skel/.config/kiro-niri-dms/cfg/keybinds.kdl`
- `etc/skel/.config/kiro-niri-dms/keybindings.txt`

## 2026.12.20

### What Changed
- **Super+Ctrl+Shift+G opens the Gaming Tweak Tool.** The key runs `gaming-tweak-tool`; when the paid Premium is installed the same command opens Premium. It sits next to Super+Ctrl+S (kiro-keybindings) and is listed in the keybindings cheatsheet.

### Technical Details
- Added in the same syntax as the existing `kiro-keybindings` (Super+Ctrl+S) binding, directly after it; no existing Super+Ctrl+Shift+G binding was present. Cheatsheet line: `super + ctrl + shift + g  gaming-tweak-tool (Steam, GameMode, game tweaks)`.

### Files Modified
- `etc/skel/.config/kiro-niri-dms/cfg/keybinds.kdl`, `etc/skel/.config/kiro-niri-dms/keybindings.txt`

## 2026.12.08

### What Changed
- **Layered defaults:** an unedited `config.kdl` becomes a loader that includes Kiro's config from the package, so later package updates reach existing users. An edited config is kept, with a note.
- **Config folder created at login** when it is missing (a desktop installed after the user was made never got it from skel), through kiro-seed-config from kiro-system-files.
- Workspace keys work on Belgian AZERTY; Super+Shift+R reloads the config (window height moved to Super+Ctrl+Shift+R).
- Alacritty colours: a broken import line is repaired at login; mako stays out of this session.

### Technical Details
- Promoted from the testing twin kiro-niri-dms-nemesis (c583a95): its tested files copied in, not merged, so the twin's docs and package name stay there.
- `/usr/share/kiro-niri-dms-nemesis` renamed to `/usr/share/kiro-niri-dms` (folder, session wrapper, notification text).
- Recipe (KIRO-PKG-BUILD-APPS): the golden-copy and hash-list install lines.
- Tested on the twin on picard and riker (logins as new and existing users, break test, ATT install test 2026-12-08).

### Files Modified
- `etc/skel/.config/kiro-niri-dms/cfg/keybinds.kdl`
- `etc/skel/.config/kiro-niri-dms/keybindings.txt`
- `etc/skel/.config/kiro-niri-dms/scripts/alacritty-colours.sh`
- `etc/skel/.config/kiro-niri-dms/scripts/keyboard-from-installer.sh`
- `usr/bin/kiro-niri-dms-session`
- `usr/share/kiro-niri-dms/loader.kdl`
- `usr/share/kiro-niri-dms/normalise`

## 2026.12.02

### What Changed
- **DMS keeps the notifications at login; mako can no longer take them.** mako comes along through
  kiro-wayland-dotfiles and D-Bus starts it when an app sends a notification before DMS is up. mako then held
  `org.freedesktop.Notifications` for the whole session: toasts in mako's style and an empty notification centre
  (riker, 2026-12-01: 5 of 9 fresh DMS logins, through kiro-news). A `mako.service` drop-in now refuses mako while
  this edition runs, like the Impasto and Caelestia editions. Other editions on the same machine keep mako.

### Technical Details
- `usr/lib/systemd/user/mako.service.d/kiro-niri-dms.conf`: `ExecCondition` refuses mako when the user manager's
  `NIRI_CONFIG` (set by the session script) points into `~/.config/kiro-niri-dms/` (`config.kdl`, or the nemesis
  twin's `.kiro-fallback.kdl`) and `niri` runs (`pgrep -x`). `$(printenv NIRI_CONFIG)` instead of `$NIRI_CONFIG`, so
  systemd's own `$` expansion in Exec lines plays no part.
- Tested on riker (Hyprland DMS SSD, 2026-12-02) with fresh users per session: inside each session the condition of
  the own edition refuses mako (exit 1) and the other edition's allows it (exit 0); `systemctl --user start
  mako.service` leaves mako stopped and `qs` keeps the name.

### Files Modified
- `usr/lib/systemd/user/mako.service.d/kiro-niri-dms.conf` (new)

## 2026.12.01

### What Changed
- **No more pink "niri: failed to load config" at the first login.** niri does not pass `NIRI_CONFIG` on to what it
  spawns, so DMS's own `niri validate` checked the absent `~/.config/niri/config.kdl` and showed its error toast (seen
  by Erik on riker; buyers reported "config konnte nicht geladen werden", 2026-11-28). The `dms run` line now exports
  `NIRI_CONFIG` (this edition's `config.kdl`) before it starts DMS. niri itself always loaded the config fine
  (`niri msg event-stream`: only `ConfigLoaded failed:false`).
- **The bar no longer vanishes for a moment at the first login.** Same change as kiro-hyprland-dms: the `dms run` line
  writes `{"currentThemeName": "dynamic"}` to `~/.config/dms/settings.json` when that file does not exist yet, so
  the first-run script needs no `dms restart`.

### Technical Details
- The toast is DMS's `Services/NiriService.qml` `validateProcess` (`niri validate`, toast "niri: failed to load
  config" when it fails after the first connection). `/proc/<pid>/environ` on riker: `niri --session` has
  `NIRI_CONFIG`, `dms run` and `qs` did not; patched, both have it and the toast is gone.
- Proven on riker (kiro-niri-dms 26.11-08 added to the Hyprland DMS install, fresh users, autologin): baseline DMS
  restarted 13 s after login; with the seed only, no restart but Erik still saw the toast; with seed + `NIRI_CONFIG`,
  two fresh first logins without the toast, no restart, theme dynamic, `niri validate` ok. Checked with
  `niri validate -c config.kdl`.
- DMS 2.1.2 (`Common/SettingsData.qml` + `settings/SettingsStore.js`): `migrateToVersion()` returns null for a file
  without `configVersion` ("hand-written … files carry no version and are authored against the current format") and
  `parse()` assigns the spec default to every missing key, so a one-key file is a complete settings file. DMS rewrites
  it at its first save (riker: 8 keys, `configVersion` 42). The old "no seed" rule was about a skel copy; this is a
  runtime seed of a file that does not exist yet, so existing settings are never touched.
- `firstrun-wallpaper.sh` is unchanged: `dynamic_theme()` finds "dynamic" and stamps without a restart; when the seed
  could not land (a future DMS renames the key) it still falls back to the old switch + restart.

### Files Modified
- `etc/skel/.config/kiro-niri-dms/cfg/autostart.kdl` (the `dms run` line)
- `CLAUDE.md`, `CHANGELOG.md`

## 2026.11.24

### What Changed
- Super+Shift+Q now closes the focused window too, like Super+Q. Every other Kiro edition (ohmychadwm, the Hyprland
  editions, sway, river, wayfire, labwc, mango) binds both; the niri editions only had Super+Q (found on riker).

### Technical Details
- `cfg/keybinds.kdl`: `Mod+Shift+Q { close-window; }` right below `Mod+Q`; the chord was free. `keybindings.txt`
  mirrors it. `niri validate` passes and the duplicate-chord scan is clean.
- Reaches new installs only (`/etc/skel`); existing installs get it with `skell`.

### Files Modified
- `etc/skel/.config/kiro-niri-dms/cfg/keybinds.kdl`
- `etc/skel/.config/kiro-niri-dms/keybindings.txt`

## 2026.11.15

### What Changed
- The screen now turns off after 15 minutes idle, like XFCE. DankMaterialShell ships every idle timeout at 0
  (never), so the screen stayed on for hours. The idle lock stays off; pick one in DMS Settings → Power if wanted.

### Technical Details
- `scripts/firstrun-wallpaper.sh`: new `screen_off()` step with its own stamp (`.firstrun-screen-off-done`). It waits
  until `dms ipc call settings get acMonitorTimeout` answers a number, then sets `acMonitorTimeout` and
  `batteryMonitorTimeout` to 900 only where they are still 0, so a timeout the user picked stays. Over IPC, not a
  seeded `settings.json`, per this repo's rule. DMS reads the value live (IdleService binds it), no restart needed.
- Proven on riker (Hyprland DMS): IPC set saves to `~/.config/dms/settings.json`; at 60 s both monitors went off
  (`dpmsStatus` false); the script took 0/0 to 900/900 and wrote the stamp; a second run left a user's 600 alone.
- Reaches new installs only (the script is copied from `/etc/skel`); existing installs get it with `skell`.
  Same change in kiro-hyprland-dms.

### Files Modified
- `etc/skel/.config/kiro-niri-dms/scripts/firstrun-wallpaper.sh`
- `CLAUDE.md`

## 2026.11.14

### What Changed
- First login now really switches DankMaterialShell to its wallpaper (Dynamic) theme. The old step never worked:
  every install stayed on DMS's purple default, so the bar and apps never followed the wallpaper.

### Technical Details
- `scripts/firstrun-wallpaper.sh`: DMS saves a setting a moment after `dms ipc call settings set`, and the step ran
  `dms restart` right away, which lost it (proven A/B on picard: restart at once = purple twice, after 2 s = Dynamic).
  It now waits 2 s, restarts, and stamps only when DMS reports `dynamic`; otherwise it retries at the next login,
  3 times at most (`.firstrun-dynamic-theme-tries`). New stamp `.firstrun-dynamic-theme-v2-done`. `theme_name()`
  only accepts a quoted answer: right after a start DMS says "No running instances", then "Target not found".
- Reaches new installs only: the script is copied from `/etc/skel` into the user's home. Tested on picard
  (hyprland-dms) and riker (KiroTux niri-dms, stuck on purple since 2026-11-03): purple -> dynamic in ~6 s,
  saved, second run is a no-op, bar stays up.

### Files Modified
- etc/skel/.config/kiro-niri-dms/scripts/firstrun-wallpaper.sh, CHANGELOG.md

## 2026.11.03

### What Changed
- Ctrl+Alt+H runs `kiro-premium-hint niri` (kiro-wayland-dotfiles) instead of an inline `sh -c` with an English
  notify-send. The notification about the premium app is now translated in 13 languages.

### Technical Details
- Same behaviour: the premium app opens when it is installed; otherwise the notification shows with its
  "Get KiroTux" button. The text and logic live once in kiro-wayland-dotfiles, which this edition depends on.

### Files Modified
- etc/skel/.config/kiro-niri-dms/cfg/keybinds.kdl

## 2026.10.24

### What Changed
- **New keybindings from ohmychadwm, where the key was free:** Super+Shift+B browser, Super+Shift+M Spotify, Super+Ctrl+Shift+A AI agent (`claude` in Alacritty), Super+Ctrl+A volume control and Alt+volume keys for 1% steps (DMS audio IPC, so the OSD shows). Super+K, Super+Ctrl+L and Super+Shift+F are niri's own window/column keys, Super+Shift+N is the DMS notification center and the mic-mute key is DMS's own; they stay as they are. New installs only (skel). Existing users: copy the new lines from `/etc/skel/.config/kiro-niri-dms/cfg/keybinds.kdl` into `~/.config/kiro-niri-dms/cfg/keybinds.kdl`; niri reloads the config by itself.

### Technical Details
- Each new bind sits next to its sibling (Mod+Shift+B after Mod+B, Mod+Ctrl+A after Mod+V, the Alt+volume pair after XF86AudioLowerVolume) and uses the edition's existing tools; no existing bind changed. niri `spawn` is argv, so the AI agent is `spawn "alacritty" "-e" "claude"`.
- `keybindings.txt` updated in the same commit; `niri validate` passes (it also rejects duplicate chords).

### Files Modified
- `etc/skel/.config/kiro-niri-dms/cfg/keybinds.kdl`
- `etc/skel/.config/kiro-niri-dms/keybindings.txt`
- `CHANGELOG.md`

## 2026.10.23

### What Changed
- **Keyboard layout switch moves to both Ctrl keys; Alt+Shift+N/P/T/F change the wallpaper.** With two layouts, Alt+Shift switched the layout the moment both keys were down, so Alt+Shift+N switched the layout and changed the wallpaper too. The layout switch is now left Ctrl + right Ctrl, as on kiro-wayfire and kiro-hyprland-dms. Alt+Shift+N/P/T/F run the same Variety commands as Alt+N/P/T/F, so the keys match the editions where Alt+Shift+N recolours. New installs only. Existing users: change `grp:alt_shift_toggle` to `grp:ctrls_toggle` in `~/.config/kiro-niri-dms/cfg/input.kdl` and copy the four `Alt+Shift` binds from `/etc/skel`.
- **Alacritty follows the wallpaper's colours.** As on kiro-hyprland-dms: a login helper gives users without an `alacritty.toml` a small one that imports DMS's `~/.config/alacritty/dank-theme.toml`. An existing `alacritty.toml` is never edited. Existing users can run `/etc/skel/.config/kiro-niri-dms/scripts/alacritty-colours.sh` once. The colours follow only when DMS uses its wallpaper (dynamic) theme.
- **The desktop follows the wallpaper's colours from the first login.** DMS started on its fixed purple theme, so the bar, apps and terminal kept the same colours whatever the wallpaper. The first-login script now switches DMS to its wallpaper (dynamic) theme once, right after it sets the Kiro wallpaper. Existing installs get it once at their next login, but only when DMS is still on that untouched default; a theme you picked stays, and later choices are never changed.

### Technical Details
- `cfg/input.kdl`: `options "grp:ctrls_toggle,compose:caps"`. `cfg/keybinds.kdl`: four `Alt+Shift+` binds after Alt+W. `cfg/autostart.kdl`: `spawn-sh-at-startup` for the new `scripts/alacritty-colours.sh` (same script as kiro-hyprland-dms). `niri validate` passes.
- Tested on picard (fresh install, `us,be`), real key presses: Ctrl+Ctrl switches layouts, and Alt+N and Alt+Shift+N each change the wallpaper, bar and terminal colours about 0.8s later. Two findings outside this package: KiroTux Niri Premium's `kirotux-appearance.kdl` replaces niri's whole `xkb` block, which drops this `options` line, so there was no layout switch at all once a layout was picked in the app. And a fresh install starts DMS on the fixed `purple` theme, so the colours don't follow the wallpaper until the theme is set to dynamic.
- `scripts/firstrun-wallpaper.sh`: two steps, each with its own stamp. The wallpaper step is unchanged (`.firstrun-wallpaper-done`). The new theme step (`.firstrun-dynamic-theme-done`) waits until `dms ipc call settings get currentThemeName` answers, runs `settings set currentThemeName dynamic` + `dms restart` only when the answer is `"purple"`, then writes its stamp; no answer means no stamp, so it retries at the next login. Its own stamp is what lets existing installs (wallpaper stamp already written) get it. Tested on riker: purple → dynamic with the wallpaper left alone, blue stays blue, both stamps → exits in 1ms. Tested on picard (kiro-niri-dms): setting the theme over IPC changes nothing until DMS restarts, even when the wallpaper is set again. With the restart the palette follows every Variety wallpaper. The script took 5s from purple to dynamic.

### Files Modified
- `etc/skel/.config/kiro-niri-dms/scripts/alacritty-colours.sh` (new)
- `etc/skel/.config/kiro-niri-dms/cfg/input.kdl`, `etc/skel/.config/kiro-niri-dms/cfg/keybinds.kdl`, `etc/skel/.config/kiro-niri-dms/cfg/autostart.kdl`
- `etc/skel/.config/kiro-niri-dms/keybindings.txt`
- `etc/skel/.config/kiro-niri-dms/scripts/firstrun-wallpaper.sh`

## 2026.10.17

### What Changed
- **X11 apps start again on an installed system.** The config pinned `DISPLAY=:0`, but SDDM's greeter Xorg keeps
  `:0`, so every X11 app launched from the session (VLC, for one) failed to connect and opened no window. niri now
  runs XWayland itself on a free display.

### Technical Details
- `cfg/autostart.kdl`: dropped `spawn-sh-at-startup "xwayland-satellite :0"`; `cfg/misc.kdl`: dropped
  `DISPLAY ":0"` from `environment {}`. niri 25.08+ starts xwayland-satellite on demand and exports `DISPLAY`.
  The `xwayland-satellite` depend stays, since niri needs the binary. Same fix as kiro-niri-noctalia, where it was
  found on real metal: VLC 3's Qt interface (X11-only) failed with `xcb_connection_has_error` on `:0` and played
  fine on niri's `:1`. Confirmed by Erik on real metal: VLC launches after upgrade + skell + re-login.

### Files Modified
- `etc/skel/.config/kiro-niri-dms/cfg/autostart.kdl`
- `etc/skel/.config/kiro-niri-dms/cfg/misc.kdl`
- `CHANGELOG.md`

## 2026.10.16

### What Changed
- **The installer's buttons are reachable in a small VM window.** In a virtual machine Calamares floated at a fixed
  1024x900, so on a screen less than ~934 px high (QEMU 1280x800) its Back/Next buttons sat off-screen. It now opens
  85% of the screen high (651 px on 800).

### Technical Details
- `cfg/calamares-vm.rule`: `default-window-height { fixed 900; }` → `{ proportion 0.85; }`; width stays `fixed 1024`.
  0.85 of a 1080-px output is ~918 px, still inside the stale 952-px X screen the rule was written for. Tested live
  in QEMU (1280x800): Calamares opens 1024x651 at y=92, fully on screen. `niri validate` passes with the rule on.
  Comment in `cfg/autostart.kdl` updated. Only the live ISO uses this file.

### Files Modified
- `etc/skel/.config/kiro-niri-dms/cfg/calamares-vm.rule`
- `etc/skel/.config/kiro-niri-dms/cfg/autostart.kdl`
- `CHANGELOG.md`

## 2026.10.14

### What Changed
- **The installer tiles again on real hardware.** Calamares now floats (1024x900) only when the live ISO runs in a virtual machine, where the floating window is still needed to keep the Next button clickable. On real metal it opens as a normal tiled window.

### Technical Details
- The Calamares `window-rule` moved from `cfg/rules.kdl` to the new `cfg/calamares-vm.rule` (no `.kdl`, so niri never reads it on its own). `rules.kdl` now has `include optional=true "calamares-vm.kdl"`. The live-ISO autostart line runs `systemd-detect-virt -q` and, in a VM, copies the rule to `cfg/calamares-vm.kdl`, then waits `sleep 1` while niri hot-reloads the new include before it starts `calamares_polkit`. Tested live on a real-metal box: niri accepts the include while the file is missing, picks the file up when it appears at runtime (next Calamares opens floating 1024x900), and with no VM the installer tiles. The line stays a single line inside the "Live ISO only" comment block, so kiro_final's `sed '/Live ISO only/,/calamares_polkit/d'` still strips it on install. `niri validate` passes with and without the file.

### Files Modified
- etc/skel/.config/kiro-niri-dms/cfg/rules.kdl, cfg/autostart.kdl, cfg/calamares-vm.rule (new)

## 2026.10.11

### What Changed
- **btop is transparent like the Hyprland edition.** Ctrl+Alt+End starts btop as `alacritty --class btop`, so niri
  sees app-id `btop` and the `Alacritty` opacity rule never matched it: btop was the only opaque terminal. New rules
  give it 0.80 when focused and 0.75 when not, the values kiro-hyprland-dms uses (parity checklist item 16). Tried
  live on the NVIDIA test box first; Erik: "looks great".

### Technical Details
- niri has one `opacity` per window rule, so active/inactive are two rules matched with `is-active=true/false`.
  No blur on niri, so the wallpaper shows through sharp. `niri validate` passes.
- New installs only: the rules ship in `/etc/skel`; existing users get them through `skell` or by copying the two
  rules.
- `keybindings.txt` header matches kiro-hyprland-dms (parity item 16, second half): title "Kiro Niri
  (DankMaterialShell)", the stale `Generated: 2026.07.04` line dropped, same `Shell:` line.

### Files Modified
- `etc/skel/.config/kiro-niri-dms/cfg/rules.kdl`
- `etc/skel/.config/kiro-niri-dms/keybindings.txt`
- `CHANGELOG.md`

## 2026.10.10

### What Changed
- **The installer keyboard layout survives `skell`.** On the test box the layout went back to US after `skell` (kiro-skell)
  copied /etc/skel over `~/.config` and restored the shipped `layout "us,be"`: the first-login script's stamp file
  survived the copy, so it never ran again. The script now has no stamp: at every login it replaces the untouched
  shipped line with the installer's layout, and leaves any line the user changed alone (to keep us,be on purpose,
  add a comment to the line: `layout "us,be" // mine`). An old stamp is removed. Tested: skell reset, de+variant,
  live ISO, user-kept us,be, user-chosen fr (each run twice); on the test box it switched niri to Belgian at once and
  `niri validate` passes.
- **Fixes carried over from kiro-hyprland-dms for the KiroTux Niri DMS ISO:**
  - **Qt apps follow the dark theme:** `kiro-kvantum-default` runs at session start (KvGnomeDark, unless the user
    picked an installed Kvantum theme). Before, Qt apps used Kvantum's built-in look.
  - **The keyboard follows the installer:** new first-login script `scripts/keyboard-from-installer.sh` puts
    `XKBLAYOUT`/`XKBVARIANT` from `/etc/vconsole.conf` into the user's `cfg/input.kdl`. No-op on the live ISO
    (stays `us,be`), on later logins (stamp) and when the user already changed the layout line.
  - **The Kiro wallpaper really shows on first login:** `firstrun-wallpaper.sh` keeps setting it until DMS reports
    it 10 times in a row, because DMS answers `wallpaper set` before its UI has finished starting.
  - **DMS shows its bar in VirtualBox:** DMS runs on Mesa llvmpipe when `systemd-detect-virt` says `oracle`.
  - **Binds:** Super+Shift+X opens `archlinux-logout` (`kiro-powermenu` needs rofi, which the ISO doesn't ship).
    Super+E and Super+F2 open Sublime Text (`subl`) instead of VS Code. New Ctrl+Alt+H opens Kirotux Niri
    Premium when it's installed, else a notification with a **Get KiroTux** button.
- Existing installs keep their `~/.config` copy; these reach new installs and users who copy the new defaults.
- **`config.kdl` ends with `include optional=true "kirotux-appearance.kdl"`**: Kirotux Niri Premium writes the
  user's changes there and niri reloads them. Optional, so it's harmless without the app. Needs niri 26.04+;
  the recipe now depends on `niri>=26.04`.
- Source repo moved from `~/KIROTUX/kiro-niri-dms` to `~/KIRO/kiro-niri-dms` and its recipe to `~/KIRO-PKG-BUILD-APPS/kiro-niri-dms`: ATT installs it from nemesis_repo, so it is a Kiro package, not KiroTux-only. Paths and links in the docs follow. The package itself is unchanged.
- **The installer's Next button can be clicked again:** Calamares now opens as a floating 1024x900 window. In a QEMU VM the Next button ignored mouse clicks; floating the window fixed it.

### Technical Details
- Calamares runs on XWayland (`QT_QPA_PLATFORM=xcb` from `calamares_polkit`). xwayland-satellite kept the X
  screen at 1698x952 after the VM display grew to 1920x1080, so the bottom of the 1020 px tall tiled window,
  where the buttons are, sat outside the X screen and received no clicks. New `window-rule` on
  `app-id="^calamares$"`: `open-floating true` + fixed `default-column-width`/`default-window-height`.
  Checked with `niri validate` on niri 26.04.

### Files Modified
- `CLAUDE.md`, `CHANGELOG.md`
- `etc/skel/.config/kiro-niri-dms/cfg/autostart.kdl`, `cfg/keybinds.kdl`, `keybindings.txt`
- `etc/skel/.config/kiro-niri-dms/scripts/firstrun-wallpaper.sh`, `scripts/keyboard-from-installer.sh` (new)
- `etc/skel/.config/kiro-niri-dms/config.kdl`
- `etc/skel/.config/kiro-niri-dms/cfg/rules.kdl`

## 2026.10.05

### What Changed
- Fixed a possible missing bar at first login, found on kiro-hyprland-dms (same script, same race). `dms run` can
  exit at once with `FATAL extract embedded UI: chtimes .../danklinux-shell/.extract-*/...: no such file or
  directory`. The first-run wallpaper script starts together with `dms run` and calls `dms ipc` straight away, and
  `dms ipc` unpacks the embedded UI itself when it isn't there yet. Two unpacks into
  `$XDG_RUNTIME_DIR/danklinux-shell/` at once make `dms run` fail. That leaves no bar and no wallpaper. The script
  now waits until DMS is up before its first `dms ipc` call.
- Added Variety wallpaper keybindings (same scheme as the Hyprland editions): Alt+N / Alt+Right next, Alt+P /
  Alt+Left previous, Alt+T trash, Alt+F favorite, Alt+Up pause, Alt+Down resume, Alt+W selector. Variety's
  wallpapers now reach DMS (kiro-variety-config, same day).
- **`QT_STYLE_OVERRIDE "kvantum"` moved into the `environment { }` block** of `cfg/misc.kdl`. The Wayland ISOs keep only
  `EDITOR` in `/etc/environment` from now on (`GTK_THEME` and `BROWSER` there caused transparent GTK 4 windows and a
  browser default that couldn't be changed); the Qt variables belong to the session.

### Technical Details
- `firstrun-wallpaper.sh` polls `pgrep -u "$(id -u)" -x qs` every 0.5s, up to 60s, before its loop. `qs` only
  starts after `dms run` has finished unpacking. If `qs` never appears, the script exits without writing the stamp,
  so it tries again at the next login.
- Not reproduced on niri itself; the cause was proven and the fix tested on kiro-hyprland-dms (2026.10.05).
- `cfg/keybinds.kdl` block after the media keys, each with a `hotkey-overlay-title`; the only existing plain-Alt
  bind is Alt+Print, so nothing was taken. `keybindings.txt` gets section 6b. Not run on niri yet: no niri install
  was available to validate the KDL; it follows the file's existing `spawn` syntax.
- Same `KEY "value"` form as the existing lines; not validated with `niri validate` (no niri install at hand).

### Files Modified
- `etc/skel/.config/kiro-niri-dms/scripts/firstrun-wallpaper.sh`
- `etc/skel/.config/kiro-niri-dms/cfg/keybinds.kdl`
- `etc/skel/.config/kiro-niri-dms/keybindings.txt`
- `etc/skel/.config/kiro-niri-dms/cfg/misc.kdl`

## 2026.10.03

### What Changed
- Docs now name `dms-shell` as the DMS dependency instead of `dms-shell-niri`. Arch `extra` folded the split package back
  into `dms-shell` (1.6.2-2) and no longer ships it; the PKGBUILD in `KIROTUX-PKG-BUILD/kiro-niri-dms` was fixed to match.

### Technical Details
- `extra/dms-shell` lists `dms-shell-niri` in `replaces=` but not in `provides=`, so pacman swaps it out on upgrade and any
  `depends` on the old name becomes unsatisfiable.

### Files Modified
- `README.md`
- `CLAUDE.md`

## 2026.09.27

### What Changed
- Reworded the `keybindings.txt` header: dropped "DO NOT EDIT BY HAND" and the generator name, added a line telling users it lists the default bindings and they can edit it to match their own. A user changed a binding, expected the file to update itself, and went looking for a generator that isn't part of Kiro.

### Technical Details
- `Generated:` now carries only the date, so the kiro-keybindings HTML/PDF footer (which prints everything after `Generated:`) shows a clean date. The new line is a `#` comment, which both kiro-keybindings parsers skip. Bindings unchanged.

### Files Modified
- `etc/skel/.config/kiro-niri-dms/keybindings.txt`

## 2026.07.09

### Fix `mds` → `dms` typo throughout the docs

**What Changed**
- The package/edition is **kiro-niri-dms** (niri + **D**ank **M**aterial **S**hell →
  DMS), and every shipped file is named `dms` — but README, CLAUDE.md and the
  earlier CHANGELOG entries had the letters transposed as `mds` (title, config
  path `~/.config/kiro-niri-dms/`, session `kiro-niri-dms.desktop` / "Kiro Niri
  DMS", wrapper `kiro-niri-dms-session`, golden copy, recipe path, flow script).
  Corrected all doc references to `dms`; the actual files were already correct.

**Files Modified**
- `README.md`, `CLAUDE.md`, `CHANGELOG.md`

## 2026.07.07

### Keyboard: US default + normalized Alt+Shift toggle

**What Changed**
- Flipped the layout order `be,us` → **`us,be`**: US QWERTY is now the default at login, Belgian AZERTY the secondary layout.
- Normalized the layout-switch option from `grp:alts_toggle` (press both Alts) to **`grp:alt_shift_toggle`** (Alt+Shift), matching the rest of the KIROTUX line. Options now `grp:alt_shift_toggle,compose:caps`.

**Technical Details**
- `grp:alt_shift_toggle` matches the CachyOS Calamares reference (`keyboard/Config.cpp` defaults the group switcher to it when a second layout exists). `compose:caps` (Caps = Compose) unchanged. `layout` / `options` in `cfg/input.kdl`.

**Files Modified**
- `etc/skel/.config/kiro-niri-dms/cfg/input.kdl`

## 2026.07.04

### What Changed
- **Initial config package.** `kiro-niri-dms` — the niri + **DankMaterialShell (DMS)** edition of
  the Kiro Wayland line. Sibling of `kiro-niri` (noctalia-shell) and `kiro-ohmyniri`
  (waybar/kiro-hyprland look): same niri compositor, DMS as the desktop shell instead. Forked from
  `kiro-niri` and re-pointed at DMS.
- **Desktop shell is DankMaterialShell**, started by the single autostart line
  `spawn-sh-at-startup "dms run"`. Launcher (spotlight) / control center / settings / lock /
  wallpaper / clipboard / notifications / volume / brightness / media are all routed through
  `dms ipc call <target> <function>` (see `cfg/keybinds.kdl`).
- **Own config folder + own session entry**, matching the sibling pattern: ships
  `kiro-niri-dms.desktop` ("Kiro Niri DMS") → a `kiro-niri-dms-session` wrapper that points niri
  at `~/.config/kiro-niri-dms/config.kdl` via `NIRI_CONFIG`. All three niri editions coexist and
  are switchable per-login. The upstream plain "Niri" greeter entry is hidden with a
  `NoDisplay=true` pacman hook; the remove-hook un-hide is guarded to only fire when neither
  sibling (`kiro-niri`, `kiro-ohmyniri`) is still installed.
- **Static Kiro focus-ring** using DMS's Material 3 default accent (`#d0bcff`). DMS pins its
  generated niri colour include to `~/.config/niri/dms/`, a path this edition does not use, so the
  focus-ring stays fixed while DMS themes its own bar + GTK apps from the wallpaper via matugen at
  runtime.
- **DMS wallpaper backdrop** wired via `layer-rule { match namespace="^quickshell$";
  place-within-backdrop true }` + `layout { background-color "transparent" }` (DMS's own blessed
  niri rule), so the wallpaper shows through the overview. A guarded first-run script
  (`scripts/firstrun-wallpaper.sh`) points DMS's wallpaper at the shipped `bg/kiro.jpg` once, on
  first login only.

### Technical Details
- `depends` swaps `noctalia-shell` → `dms-shell-niri` (Arch `extra`; pulls `dms-shell`,
  `quickshell`, `dgop`, `accountsservice`, `niri`) and adds `matugen`, `cava`, `kimageformats`.
  `power-profiles-daemon` is an **optdepend** (DMS `powerprofile` IPC talks to it) — `tuned-ppd`
  from the upstream DMS package list was rejected because it conflicts with `power-profiles-daemon`.
  `xdg-desktop-portal-gnome` stays an optdepend (screencast only; pulls GNOME/nautilus).
- No DMS `settings.json` is shipped — DMS generates its own at runtime, and a hand-seeded partial
  file risks breaking its schema; the wallpaper is set over IPC by the first-run script instead.

### Files Modified
- New source repo `kiro-niri-dms/` (config tree, session wrapper, hide-upstream hook + helper,
  session desktop entry, README/CHANGELOG/CLAUDE) and recipe
  `KIROTUX-PKG-BUILD/kiro-niri-dms/` (PKGBUILD + build.sh + kiro-niri-dms.install).

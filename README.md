# reika-epoch

The meta repository of [Reika DE](https://github.com/ReikaDE), a Wayland
desktop environment: the component list, the versions every component shares,
repository templates, reusable CI workflows, and one entry point to build
everything.

## Installing

Reika is for Arch Linux and distributions based on it, such as CachyOS. It
needs systemd, and `dbus-broker` as the user's D-Bus (`dbus-broker-units`,
the default on Arch). **It is not ready for daily use yet.**

There are seven packages, each built from the `packaging/arch` folder of its
repository:

| Package | What it is |
| --- | --- |
| `reika-theme` | The themes |
| `reika-fonts` | Chakra Petch, and the rules for Japanese and Han text (IBM Plex and Noto come from Arch) |
| `reika-comp` | The compositor |
| `reika-session` | The session, which the login screen starts |
| `reika-shell` | The panel, the launcher, the desktop, notifications, the lock screen, and polkit's prompts |
| `reika-settings` | The settings app |
| `reika-desktop` | No files: it brings in all of the above, portals, PipeWire, Xwayland, polkit, fuzzel (the session's menus), and a Secret Service, and names the rest as optional. It is built with `reika-session` |

**No package changes anything in `/etc` or in your home folder, or enables
a login screen.** The steps below that do are yours to take.

The commands work in bash, zsh, and fish (CachyOS's default shell).

**What building needs:** about 15 GB of free space where you build (the
.NET packages build the toolkit and the Avalonia fork, whose checkout is
large), and the network. Do not build in a `/tmp` that is in memory.
`makepkg -s` installs the rest: Rust (`cargo`), `dotnet-sdk-10.0`, `just`,
`clang`, and `lld`. If your Rust comes from rustup in your home folder, it
is no package: add `-d` to `makepkg` (then `makepkg` checks no
dependencies, so keep the order below). `--nocheck` skips each package's
tests, which take a while.

### Only Reika

On a system without another desktop:

1. **Before the packages:** GNOME Keyring keeps passwords, and Alacritty is
   the terminal of Meta+Enter. Without GNOME Keyring first, pacman asks
   which password service to use.

   ```sh
   sudo pacman -S --needed base-devel git gnome-keyring alacritty
   ```

2. **The repositories,** in a folder of your own:

   ```sh
   mkdir -p ~/ReikaDE && cd ~/ReikaDE
   git clone https://github.com/ReikaDE/reika-theme.git
   git clone https://github.com/ReikaDE/reika-fonts.git
   git clone https://github.com/ReikaDE/reika-comp.git
   git clone https://github.com/ReikaDE/reika-session.git
   git clone https://github.com/ReikaDE/reika-shell.git
   git clone https://github.com/ReikaDE/reika-settings.git
   ```

3. **The packages, in this order.** Each needs the ones before it.
   `reika-session` makes two packages, and only `reika-session` is
   installed at first: `reika-desktop` needs the shell and the settings app.

   ```sh
   cd ~/ReikaDE/reika-theme/packaging/arch && makepkg -si
   cd ~/ReikaDE/reika-fonts/packaging/arch && makepkg -si
   cd ~/ReikaDE/reika-comp/packaging/arch && makepkg -si
   cd ~/ReikaDE/reika-session/packaging/arch && makepkg -s && sudo pacman -U reika-session-0*.pkg.tar.zst
   cd ~/ReikaDE/reika-shell/packaging/arch && makepkg -si
   cd ~/ReikaDE/reika-settings/packaging/arch && makepkg -si
   cd ~/ReikaDE/reika-session/packaging/arch && sudo pacman -U reika-desktop-*.pkg.tar.zst
   ```

   Except for `reika-fonts`, a package builds the latest commit on GitHub.
   To build the commit checked out in a folder instead (what is not
   committed is left out), name it in `REIKA_SRC`:

   ```sh
   REIKA_SRC=~/ReikaDE/reika-comp makepkg -si
   ```

4. **The keyring's password is your login's,** with three lines that you
   add yourself. At the end of the login screen's file in `/etc/pam.d`
   (`/etc/pam.d/greetd` for greetd):

   ```
   auth       optional   pam_gnome_keyring.so
   session    optional   pam_gnome_keyring.so auto_start
   ```

   At the end of `/etc/pam.d/passwd`, so that `passwd` changes both:

   ```
   password   optional   pam_gnome_keyring.so use_authtok
   ```

   **Without them,** every login asks for the keyring's password. Do not
   log in automatically: that leaves a prompt, or a keyring without a
   password that anyone who can read the disk can read.

5. **A login screen,** if you have none. Any that lists Wayland sessions
   works. For example, greetd with tuigreet:

   ```sh
   sudo pacman -S greetd greetd-tuigreet
   ```

   In `/etc/greetd/config.toml`, under `[default_session]`:

   ```toml
   command = "tuigreet --time --remember --remember-session --sessions /usr/share/wayland-sessions"
   ```

   Then `sudo systemctl enable greetd`, and restart.

6. Choose **Reika** in the login screen.

### Japanese

Reika's own programs speak English and Japanese.

1. **The locale:** in `/etc/locale.gen`, remove the `#` in front of
   `ja_JP.UTF-8 UTF-8`, then run `sudo locale-gen`.
2. **Typing Japanese:** `sudo pacman -S --needed fcitx5 fcitx5-mozc
   fcitx5-configtool`. Log out and in again, then add Mozc in fcitx5's
   settings (`fcitx5-configtool`).
3. In **Settings**, **Region & language**, choose Japanese, and log out
   when it asks. This writes `~/.config/locale.conf`, so it is only for
   you, and the rest of the system keeps its language.

### Beside KDE

**Keep KWallet, and do not install GNOME Keyring:** it takes KWallet's
place, also in Plasma. `reika-desktop` takes KWallet as its Secret Service,
and `kwallet-pam`, which Plasma has, opens the wallet at login. Leave out
step 1's `gnome-keyring` and step 4; build and install the packages as in
steps 2 and 3, log out, and choose **Reika** in the login screen.

- **mako is optional** (the shell has notifications). If it is installed,
  `reika-session` keeps it out of Plasma
  (`/usr/lib/systemd/user/mako.service.d/reika-not-in-plasma.conf`), as
  otherwise it can take Plasma's notifications. To use mako in Plasma as
  well, put an empty file of the same name in
  `~/.config/systemd/user/mako.service.d/`.
- **A browser or Electron profile that you also use in KDE** must find
  its key in KWallet at every start, or it can lose its cookies and
  passwords for good. Reika's menu entries and links start the listed
  programs with `--password-store=kwallet6`, and only while the wallet is
  open; a start from a terminal does not get it. Back up the profile and
  the wallet first, and read `reika-session`'s README, "Browsers, Electron
  programs, and the keyring", for what Reika checks and where that ends.
- **If a password prompt comes up when a browser starts, do not cancel
  it.**

### Updating

`makepkg` writes each package's version into its `PKGBUILD`, so put those
back before you pull:

```sh
cd ~/ReikaDE
git -C reika-theme restore packaging/arch/PKGBUILD && git -C reika-theme pull
git -C reika-fonts restore packaging/arch/PKGBUILD && git -C reika-fonts pull
git -C reika-comp restore packaging/arch/PKGBUILD && git -C reika-comp pull
git -C reika-session restore packaging/arch/PKGBUILD && git -C reika-session pull
git -C reika-shell restore packaging/arch/PKGBUILD && git -C reika-shell pull
git -C reika-settings restore packaging/arch/PKGBUILD && git -C reika-settings pull
```

Then build in the same order. A package's version counts its commits, so
pacman takes the new one as newer.
`reika-desktop` needs the `reika-session` of its own build, so those two are
installed together:

```sh
cd ~/ReikaDE/reika-theme/packaging/arch && makepkg -si
cd ~/ReikaDE/reika-fonts/packaging/arch && makepkg -si
cd ~/ReikaDE/reika-comp/packaging/arch && makepkg -si
cd ~/ReikaDE/reika-session/packaging/arch && makepkg -si
cd ~/ReikaDE/reika-shell/packaging/arch && makepkg -si
cd ~/ReikaDE/reika-settings/packaging/arch && makepkg -si
```

Log out and in again afterward.

**Packages that you were given** are installed together instead:

```sh
sudo pacman -U reika-*.pkg.tar.zst
```

### Going back

Choose another session in the login screen. To remove Reika:

```sh
sudo pacman -Rns reika-desktop reika-settings reika-shell reika-session reika-comp reika-fonts reika-theme
```

Then take out the PAM lines that you added, and the login screen that you
enabled (`sudo systemctl disable greetd`, and enable the one from before).
`gnome-keyring` and `alacritty` stay installed until you remove them, and
GNOME Keyring's passwords stay in `~/.local/share/keyrings`. Reika leaves
nothing in your systemd. Its log (`~/.local/state/reika`), your settings
(`~/.config/reika`), and the language you chose (`~/.config/locale.conf`)
stay until you delete them.

## Layout

Components are separate repositories, checked out next to this one:

```
ReikaDE/
  reika-epoch/      this repository
  smithay/          fork, branch reika/main
  Avalonia/         fork, branch reika/main
  reika-comp/
  reika-toolkit/
  ...
```

Set `REIKA_ROOT` to use another directory.

| File | Contents |
| --- | --- |
| `components.list` | Every component: repository, kind (`rust`, `dotnet`, `assets`, `fork`), license, phase |
| `pins.env` | Shared versions: the Smithay fork revision, Avalonia and the Avalonia fork, NWayland, Tmds.DBus, the .NET SDK floor |
| `templates/` | Starting files for new repositories (`common` plus one directory per kind) |
| `.github/workflows/` | Reusable CI: `rust.yml`, `dotnet.yml`, `reuse.yml`, and `package.yml` (builds the Arch package, installs it, and runs the component's `packaging/arch/check-installed.sh`) |
| `templates/licenses/` | License texts copied into new repositories: GPL-3.0-or-later, MIT, CC-BY-NC-4.0, CC0-1.0 |

## Recipes

```sh
just status                 # components and their checkouts
just clone                  # clone missing components (or: just clone reika-comp)
just avalonia-feed          # build ReikaDE.Avalonia.Wayland into the local feed
just build                  # build every checkout (also: test, install)
just check-pins             # compare checkouts with pins.env
just new NAME KIND LICENSE  # create a component from the templates
```

## Forks

`ReikaDE/smithay` and `ReikaDE/Avalonia` keep their upstream names. In both,
each change sits on its own `reika/<topic>` branch from the pinned upstream
base (the form proposed upstream), and `reika/main` stacks all of them; Reika
builds against `reika/main` at the revision in `pins.env`.

- **smithay:** base `54cf9c10`; topics `reika/hdr-connector-properties`,
  `reika/drm-restore-state`, `reika/x11-fullscreen-monitors`.
- **Avalonia:** base `12.2.0` plus
  [AvaloniaUI/Avalonia#22945](https://github.com/AvaloniaUI/Avalonia/pull/22945)
  (`pr/22945`); topics `reika/layer-stretch-and-text-input`,
  `reika/text-input-any-role`, `reika/layer-activation`,
  `reika/layer-output-and-setters`, `reika/session-lock`. `reika/main` also
  carries `reika/`, the standalone build of `Avalonia.Wayland`.

Bumping a pin: rebase the topic branches onto the new base, rebuild
`reika/main`, update `pins.env`, run `just check-pins`, then update the
components.

## License

MIT, see `LICENSES/`. Each component states its own license.

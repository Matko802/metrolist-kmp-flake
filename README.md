# metrolist-kmp-flake

Metrolist desktop — a YouTube Music client built with Compose Multiplatform —
packaged from the upstream nightly Linux AppImage.

- Source: `Metrolist-Desktop-linux-x64.AppImage`, downloaded with `fetchurl`
  from an immutable mirror in this repo's
  [`mirror` release](https://github.com/Matko802/metrolist-kmp-flake/releases/tag/mirror)
  and pinned by URL and hash in `sources.nix`. The upstream `nightly` release
  is a rolling tag whose asset is replaced throughout the day, so the mirror
  stores every build under a unique name; once pinned, a hash never goes stale
- Binary: `metrolist-kmp-flake` (with `.desktop` launcher and the Metrolist icon)
- Extra runtime libraries: WebKitGTK 4.1 (`libwebkit2gtk-4.1.so.0`) for the
  embedded login / Last.fm web views, plus GLib-Networking wired into
  `GIO_EXTRA_MODULES` so GIO/WebKit has a TLS backend
  (fixes "TLS support is not available")
- System font: Compose Desktop resolves its "System" font option through the
  hardcoded aliases `Noto Sans`, `DejaVu Sans`, and `Arial`. The wrapper points
  `FONTCONFIG_FILE` at a generated config that remaps those names to the font
  passed as `systemFont` (default `sans-serif`)
- Wayland scale: the app auto-detects GNOME, KDE, Hyprland, Sway, and
  `wlr-randr` outputs, but niri does not expose `wlr-randr`. Pass
  `waylandScale = "1.2"` to set `METROLIST_FORCE_SCALE` so the UI matches the
  compositor's output scale from the first frame
- Platform: `x86_64-linux`

## Try it

```bash
nix run .
```

## Use in your NixOS flake

```nix
# flake.nix inputs
metrolist-kmp-flake = {
  url = "github:Matko802/metrolist-kmp-flake";
  inputs.nixpkgs.follows = "nixpkgs";
};
```

```nix
# overlay
nixpkgs.overlays = [ inputs.metrolist-kmp-flake.overlays.default ];
```

```nix
users.users."you".packages = with pkgs; [
  (metrolist-kmp-flake.override {
    systemFont = "DepartureMono Nerd Font";
    waylandScale = "1.2";
  })
];
```

## Known issues

- **Floating search is broken upstream** ([#4699](https://github.com/MetrolistGroup/Metrolist/issues/4699),
  [#4739](https://github.com/MetrolistGroup/Metrolist/issues/4739)): with
  Appearance → *Floating search* enabled, clicking the search bar or pressing
  `Ctrl+K` opens an overlay that never receives keyboard focus, so search
  appears dead until `Escape` is pressed. Keep the setting off (the default) to
  use the inline search bar; the fix is pending in
  [PR #4762](https://github.com/MetrolistGroup/Metrolist/pull/4762) and will be
  picked up automatically once it lands in a nightly build.

## Update

`sources.nix` is the only file that needs to change between releases.

The flake reads it through the `nightly-sources` input, which follows the
`nightly` tag of this repository:

```nix
nightly-sources = {
  url = "github:Matko802/metrolist-kmp-flake/nightly";
  flake = false;
};
```

`nix flake update` in this repository re-resolves that tag, so the package
follows the newest nightly without running `scripts/update.sh`. Consumers get
the same result from `nix flake update metrolist-kmp-flake`.

The tag always carries the current `sources.nix`, and `flake.lock` pins the
same revision. Nix honours a flake's own lock for its inputs, so the lock has to
be re-synced whenever the tag moves; otherwise consumers keep resolving the
nightly they locked earlier.

Automatically: the `Update Metrolist` GitHub Actions workflow polls upstream
every 5 minutes (the shortest interval GitHub schedules) and on manual dispatch.
A lightweight check reads the current `nightly` release from the GitHub API and
compares it with `sources.nix`; only when it changed does the workflow install
Nix, download the asset, check the published SHA-256 digest, upload it to the
`mirror` release under a unique name, rewrite `sources.nix`, build the package,
commit `sources.nix`, move the `nightly` tag to that commit, and commit the
matching `flake.lock`. Scheduled runs can start a few minutes late when GitHub
is busy.

The mirror is what makes stale locks safe: each upstream build gets its own
release asset, so a consumer pinned to an old revision keeps fetching the exact
bytes its hash was computed from, even after upstream replaces the `nightly`
asset.

Manually (set `GH_TOKEN` to mirror; without it the script pins the mutable
upstream URL):

```bash
GH_TOKEN=... nix run .#update              # mirror and re-pin the current nightly
GH_TOKEN=... nix run .#update -- --check   # exit 1 when sources.nix is stale
```

After a manual run, publish the pin the same way the workflow does:

```bash
version="$(sed -n 's/^  version = "\(.*\)";$/\1/p' sources.nix)"
git add sources.nix && git commit -m "metrolist: update to ${version}" && git push
git tag -f nightly && git push --force origin nightly
nix flake update nightly-sources --refresh
git add flake.lock && git commit -m "metrolist: sync flake.lock" && git push
```

Note that scheduled workflows are disabled by GitHub after 60 days without
repository activity; re-enable them from the Actions tab if that happens.

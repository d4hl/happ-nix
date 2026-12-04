# happ-nix

> A Nix wrapper for [Happ](https://github.com/Happ-proxy/happ-desktop) — a proxy client
> (VLESS/VMess/Trojan/Shadowsocks) with a TUN daemon.

[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](LICENSE)

Built from the official `.deb` package, unpacked into the Nix store, with
**working HWID support** on modern NixOS (dbus-broker).

# ! WARNING !
### When using the NixOS module, happd is granted with full root privileges. Use it with caution.
### If you have an idea on how to restrict its privileges using Linux capabilities, please consider opening a pull request.

> [!IMPORTANT]
> Use the `release` branch for regular installs. It follows the Happ release
> marked **Latest** on GitHub. The `main` branch also receives pre-releases, which
> may break your installation.

## Quick start

```bash
# Run GUI directly
nix run github:d4hl/happ-nix/release
# or
nix run github:d4hl/happ-nix/release#happ
```

## Flake outputs

| Output                          | Description                          |
| ------------------------------- | ------------------------------------ |
| `packages.x86_64-linux.happ`    | Happ package with Happ GUI and happd |
| `packages.x86_64-linux.default` | Same as above                        |
| `apps.x86_64-linux.default`     | Launches the Happ GUI                |
| `overlays.default`              | Overlay providing `pkgs.happ`        |
| `nixosModules.default`          | NixOS module with TUN daemon support |

## Installing on NixOS

```nix
{
  inputs.happ-nix.url = "github:d4hl/happ-nix/release";

  outputs = { nixpkgs, happ-nix, ... }: {
    nixosConfigurations.nixos = nixpkgs.lib.nixosSystem {
      modules = [
        happ-nix.nixosModules.default
        { programs.happ.enable = true; }
      ];
    };
  };
}
```

### Module options

| Option                         | Default | Description                              |
| ------------------------------ | ------- | ---------------------------------------- |
| `programs.happ.enable`         | `false` | Enables Happ GUI and happd               |
| `programs.happ.package`        | `happ`  | Custom Happ package                      |
| `programs.happ.tunMode.enable` | `false` | Enables TUN mode and the systemd service |

## TUN mode configuration

```nix
{
  programs.happ = {
    enable = true;
    tunMode.enable = true;
  };
}
```

Enables:

* `happd` systemd service (running as root)
* `/var/lib/dbus/machine-id` → `/etc/machine-id` symlink (HWID fix)
* `networking.firewall.checkReversePath = "loose"`
* `networking.firewall.trustedInterfaces = [ "tun0" ]`
* `tun` kernel module

## Overlay only

```nix
nixpkgs.overlays = [ happ-nix.overlays.default ];
```

## Notes

* Currently only `x86_64-linux` is supported.
* The binary is proprietary but for now `allowUnfree` is not required.
* Lots of things are not tested, for example Hysteria2 configs.

## License

[GPL-3.0](LICENSE)

## Thanks

Inspired by the original NixOS module:
[MrShitFox/happ-nixos](https://github.com/MrShitFox/happ-nixos).


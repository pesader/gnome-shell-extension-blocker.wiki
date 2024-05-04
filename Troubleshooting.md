# Error: hBlock not installed

![image](https://github.com/pesader/gnome-shell-extension-blocker/assets/65264536/8bb4df7b-1078-460e-bd02-20201792a703)

Blocker depends on a utility named [hBlock](https://github.com/hectorm/hblock/) to work, so you will get a notification saying "Error: hBlock not installed" in case you try to use Blocker without installing it. Here is how you can install hBlock on some distros, using their package managers:

## Packages

### Arch Linux

A package for Arch Linux users is [available in the `extra` repository](https://archlinux.org/packages/extra/any/hblock/).

```sh
pacman -S hblock
```

### DragonFlyBSD

A package for DragonFlyBSD users is [available in DPorts](https://github.com/DragonFlyBSD/DPorts/tree/master/net/hblock/).

```sh
pkg install hblock
```

### Fedora

A package for Fedora users is [available in COPR](https://copr.fedorainfracloud.org/coprs/pesader/hblock/).

```sh
dnf copr enable pesader/hblock
dnf install hblock
```

### FreeBSD

A package for FreeBSD users is [available in FreshPorts](https://www.freshports.org/net/hblock/).

```sh
pkg install hblock
```

### Haiku OS

A package for Haiku OS users is [available in HaikuPorts](https://github.com/haikuports/haikuports/tree/master/net-firewall/hblock).

```sh
pkgman install hblock
```

### macOS

A package for macOS users is [available in Homebrew](https://formulae.brew.sh/formula/hblock).

```sh
brew install hblock
```

### Node.js

A package for Node.js users is [available in npm](https://www.npmjs.com/package/hblock).

```sh
npm install -g hblock
```
or
```sh
npx hblock
```

### Nix

A package for Nix users is [available in the stable channel](https://search.nixos.org/packages?show=hblock).

```sh
nix-shell -p hblock
```

### Void Linux

A package for Void Linux users is [available in the main repository](https://github.com/void-linux/void-packages/tree/master/srcpkgs/hblock).

```sh
xbps-install -S hblock
```

## Manual installation

If a package is not available for your distro, you can install hblock manually by running the following commands:

```sh
curl -o /tmp/hblock 'https://raw.githubusercontent.com/hectorm/hblock/v3.4.4/hblock' \
  && echo '7ad94c8525e6076c56b9209ed73d132b8b9600a2e5e9738b3cdc02839d6d4215  /tmp/hblock' | shasum -c \
  && sudo mv /tmp/hblock /usr/local/bin/hblock \
  && sudo chown 0:0 /usr/local/bin/hblock \
  && sudo chmod 755 /usr/local/bin/hblock
```

---

Sources: [[1]](https://github.com/hectorm/hblock?tab=readme-ov-file#installation), [[2]](https://github.com/hectorm/hblock/blob/master/PACKAGES.md)
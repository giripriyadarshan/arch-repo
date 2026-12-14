# Grafr Arch Linux Repository

Signed Pacman repository and `PKGBUILD` for [Grafr](https://github.com/giripriyadarshan/grafr) (`x86_64` and `aarch64`).

**GPG Signing Key Fingerprint:** `CED6C117CF32AC79EDBDF3193A34B258F6DA2BBB`

## Installation via Pacman Repository

1. Import and locally sign the repository GPG key:

```sh
curl -fsSL https://giripriyadarshan.github.io/arch-repo/public.gpg | sudo pacman-key --add -
sudo pacman-key --lsign-key CED6C117CF32AC79EDBDF3193A34B258F6DA2BBB
```

2. Add the repository to `/etc/pacman.conf`:

```ini
[grafr]
Server = https://giripriyadarshan.github.io/arch-repo/$arch
```

3. Sync and install:

```sh
sudo pacman -Syu grafr
```

## Fallback: Building with `makepkg`

While AUR registration is closed, an updated `PKGBUILD` is also published at the root of this repository on each release:

```sh
git clone https://github.com/giripriyadarshan/arch-repo.git
cd arch-repo
makepkg -si
```

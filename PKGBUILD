# Maintainer: Giri Priyadarshan <github@services.giripriyadarshan.com>
pkgname=grafr-bin
pkgver=0.1.2
pkgrel=1
pkgdesc="Local-first W3C semantic codebase graph, architectural control plane, and verification oracle"
arch=('x86_64' 'aarch64')
url="https://github.com/giripriyadarshan/grafr"
license=('custom:MITNC-1.0')
depends=('gcc-libs' 'glibc')
optdepends=('dbus: OS keyring credential storage via Secret Service')
provides=('grafr')
conflicts=('grafr')
source_x86_64=("$pkgname-$pkgver-x86_64.tar.xz::https://github.com/giripriyadarshan/grafr/releases/download/v$pkgver/grafr-cli-x86_64-unknown-linux-gnu.tar.xz")
source_aarch64=("$pkgname-$pkgver-aarch64.tar.xz::https://github.com/giripriyadarshan/grafr/releases/download/v$pkgver/grafr-cli-aarch64-unknown-linux-gnu.tar.xz")
sha256sums_x86_64=('59c8598501c95bac3568b98fb90c0d7f45c128769cb43b606ad81aa336dfb5d3')
sha256sums_aarch64=('7e2412454b16871183bc22640e7c3831f3f1136f9eb82e1f1bbb8f4680d3c3a3')

package() {
  local _bin
  _bin="$(find "${srcdir}" -type f -name grafr | head -n 1)"
  install -Dm755 "${_bin}" "${pkgdir}/usr/bin/grafr"
  local _dir
  _dir="$(dirname "${_bin}")"
  [ -f "${_dir}/LICENSE" ] && install -Dm644 "${_dir}/LICENSE" "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
}

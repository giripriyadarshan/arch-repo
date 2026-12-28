# Maintainer: Giri Priyadarshan <github@services.giripriyadarshan.com>
pkgname=grafr-bin
pkgver=0.2.0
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
sha256sums_x86_64=('ad18e566c96b684f7363d76c86f42eb6f51926e288d5b7564c91afd69c76dcda')
sha256sums_aarch64=('4c95620129cfd05100593d03c1b40551d052d8257b759277fc9e979e84ce5229')

package() {
  local _bin
  _bin="$(find "${srcdir}" -type f -name grafr | head -n 1)"
  install -Dm755 "${_bin}" "${pkgdir}/usr/bin/grafr"
  local _dir
  _dir="$(dirname "${_bin}")"
  [ -f "${_dir}/LICENSE" ] && install -Dm644 "${_dir}/LICENSE" "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
}

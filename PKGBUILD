# Maintainer: Giri Priyadarshan <github@services.giripriyadarshan.com>
pkgname=grafr-bin
pkgver=0.1.0
pkgrel=1
pkgdesc="Local-first W3C semantic codebase graph, architectural control plane, and verification oracle"
arch=('x86_64' 'aarch64')
url="https://github.com/giripriyadarshan/grafr"
license=('MIT' 'Apache-2.0')
depends=('gcc-libs' 'glibc')
optdepends=('dbus: OS keyring credential storage via Secret Service')
provides=('grafr')
conflicts=('grafr')
source_x86_64=("$pkgname-$pkgver-x86_64.tar.xz::https://github.com/giripriyadarshan/grafr/releases/download/v$pkgver/grafr-cli-x86_64-unknown-linux-gnu.tar.xz")
source_aarch64=("$pkgname-$pkgver-aarch64.tar.xz::https://github.com/giripriyadarshan/grafr/releases/download/v$pkgver/grafr-cli-aarch64-unknown-linux-gnu.tar.xz")
sha256sums_x86_64=('2f4fb3156021f341e1f1f64893e76d0e0ecbadef8aad30fdfa94698bab95be9f')
sha256sums_aarch64=('4d8ccf6fdcac7f3d8aa48ca4f57bab629abc4e4c9233deaa33abd8a802dd9d23')

package() {
  local _bin
  _bin="$(find "${srcdir}" -type f -name grafr | head -n 1)"
  install -Dm755 "${_bin}" "${pkgdir}/usr/bin/grafr"
  local _dir
  _dir="$(dirname "${_bin}")"
  [ -f "${_dir}/LICENSE-MIT" ] && install -Dm644 "${_dir}/LICENSE-MIT" "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE-MIT"
  [ -f "${_dir}/LICENSE-APACHE" ] && install -Dm644 "${_dir}/LICENSE-APACHE" "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE-APACHE"
}

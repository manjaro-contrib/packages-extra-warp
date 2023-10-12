# Maintainer: Mark Wagie <mark at manjaro dot org>
# Contributor: Igor Dyatlov <dyatlov.igor@protonmail.com>
# Contributor: Rafael Fontenelle <rafaelff@gnome.org>

pkgname=warp
pkgver=0.6.0
pkgrel=1
pkgdesc="Fast and secure file transfer"
arch=('x86_64' 'aarch64')
url="https://apps.gnome.org/Warp"
license=('GPL3')
depends=('libadwaita')
makedepends=('cargo' 'git' 'itstool' 'meson')
checkdepends=('appstream' 'appstream-glib')
optdepends=('yelp: View help')
options=('!lto')
_commit=4609d449c3df7f4785e30d573a9f00fdf1b62b9f  # tags/v0.6.0^0
source=("git+https://gitlab.gnome.org/World/warp.git#commit=$_commit")
sha256sums=('SKIP')

pkgver() {
  cd "$srcdir/$pkgname"
  git describe --tags | sed 's/^v//;s/-/+/g'
}

prepare() {
  cd "$srcdir/$pkgname"
  export CARGO_HOME="$srcdir/cargo-home"
  export RUSTUP_TOOLCHAIN=stable
  cargo fetch --target "$CARCH-unknown-linux-gnu"

  # Temporary solution to the binary name conflict
  # https://www.yesodweb.com/book/web-application-interface
  # https://bugs.archlinux.org/task/76026
  sed -i 's|warp %u|warp-share %u|g' data/app.drey.Warp.desktop.in.in
}

build() {
  export CARGO_HOME="$srcdir/cargo-home"
  export RUSTUP_TOOLCHAIN=stable
  arch-meson "$pkgname" build
  meson compile -C build
}

check() {
  meson test -C build --print-errorlogs || :
}

package() {
  meson install -C build --destdir "$pkgdir"

  mv "$pkgdir/usr/bin/warp" "$pkgdir/usr/bin/warp-share"
}

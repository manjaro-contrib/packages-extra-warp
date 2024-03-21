# Maintainer: Mark Wagie <mark at manjaro dot org>
# Contributor: Igor Dyatlov <dyatlov.igor@protonmail.com>
# Contributor: Rafael Fontenelle <rafaelff@gnome.org>

pkgname=warp
pkgver=0.6.2
pkgrel=2
pkgdesc="Fast and secure file transfer"
arch=('x86_64' 'aarch64')
url="https://apps.gnome.org/Warp"
license=('GPL-3.0-or-later')
depends=('libadwaita')
makedepends=('cargo' 'git' 'itstool' 'meson')
checkdepends=('appstream' 'appstream-glib')
optdepends=('yelp: View help')
_commit=1daa60691aa1a697acaff55450dcccb085023fc7  # tags/v0.6.2^0
source=("git+https://gitlab.gnome.org/World/warp.git#commit=$_commit")
sha256sums=('SKIP')

pkgver() {
  cd "$pkgname"
  git describe --tags | sed 's/^v//;s/-/+/g'
}

prepare() {
  cd "$pkgname"
  CFLAGS+=" -ffat-lto-objects"
  export CARGO_HOME="$srcdir/cargo-home"
  export RUSTUP_TOOLCHAIN=stable
  cargo fetch --target "$CARCH-unknown-linux-gnu"

  # Temporary solution to the binary name conflict
  # https://www.yesodweb.com/book/web-application-interface
  # https://gitlab.archlinux.org/archlinux/packaging/packages/haskell-wai-app-static/-/issues/1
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
  meson install -C build --no-rebuild --destdir "$pkgdir"

  mv "$pkgdir/usr/bin/warp" "$pkgdir/usr/bin/warp-share"
}

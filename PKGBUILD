# Maintainer: Adanelia <89346212+Adanelia@users.noreply.github.com>

pkgname=fcitx5-sunpinyin
pkgver=5.1.13
pkgrel=1
pkgdesc="Sunpinyin input method engine for Fcitx 5"
arch=('x86_64')
url="https://github.com/Adanelia/fcitx5-sunpinyin"
license=('GPL-2.0-or-later')
depends=('fcitx5' 'sunpinyin' 'sunpinyin-data')
makedepends=('cmake' 'ninja' 'gettext' 'pkgconf' 'fcitx5-chinese-addons')
optdepends=('fcitx5-chinese-addons: Fcitx 5 punctuation integration')
source=("$pkgname-$pkgver.tar.gz::https://github.com/Adanelia/$pkgname/archive/refs/tags/$pkgver.tar.gz"
        "fix-nonexistent-sunpinyin-include-dirs.patch")
sha512sums=('SKIP'
            '679f20d673da86c0d493bb63a1488e8115e2f1f8fb46383ebb0d6a96dcad80efba6aa2e942c452e2e01a62ebcfe65d3facee273f98fe31ddf717e3c3f65b987d')

# Arch's sunpinyin-2.0.pc lists include directories that are not installed.
prepare() {
  cd "$pkgname-$pkgver"
  patch -Np1 -i "$srcdir/fix-nonexistent-sunpinyin-include-dirs.patch"
}

build() {
  cmake -S "$pkgname-$pkgver" -B build -G Ninja \
    -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_INSTALL_PREFIX=/usr \
    -DCMAKE_INSTALL_LIBDIR=lib
  cmake --build build
}

check() {
  ctest --test-dir build --output-on-failure
}

package() {
  DESTDIR="$pkgdir" cmake --install build
}

# Maintainer: Your Name <you@example.com>
pkgname=fzgrep
pkgver=1.0.3
pkgrel=1
pkgdesc="High-performance OpenMP-parallelized fuzzy and exact stream matcher"
arch=('x86_64')
url="https://github.com/xsigil/fzgrep"
license=('MIT')
depends=('gcc-libs')
makedepends=('gcc' 'make')
checkdepends=('bash')
source=("${pkgname}-${pkgver}.tar.gz::https://github.com/xsigil/${pkgname}/archive/refs/tags/v${pkgver}.tar.gz")
sha256sums=('4e75cfb8565af44101acce67a8fff13d0d8d51e58add4e60ee45f0f0ae54ff45')

build() {
    cd "${pkgname}-${pkgver}"
    make all
}

#check() {
#    cd "${pkgname}-${pkgver}"
#    make test
#}

package() {
    cd "${pkgname}-${pkgver}"
    # Makefile の install ターゲットを DESTDIR/PREFIX 経由で呼び出す
    make PREFIX="${pkgdir}/usr" install

    # ライセンスファイルの配置
    if [ -f LICENSE ]; then
        install -Dm644 LICENSE "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
    fi
}

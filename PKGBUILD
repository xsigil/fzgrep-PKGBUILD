# Maintainer: Masahiro Sugaya <xsigil@section-9.sh>
pkgname=fzgrep
pkgver=1.1.0
pkgrel=1
pkgdesc="High-performance OpenMP-parallelized fuzzy and exact stream matcher"
arch=('x86_64')
url="https://github.com/xsigil/fzgrep"
license=('GPL-2.0-only')
depends=('gcc-libs')
makedepends=('gcc' 'make')
checkdepends=('bash')
source=("${pkgname}-${pkgver}.tar.gz::https://github.com/xsigil/${pkgname}/archive/refs/tags/v${pkgver}.tar.gz")
sha256sums=('SKIP')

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

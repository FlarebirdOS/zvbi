pkgname=zvbi
pkgver=0.2.44
pkgrel=1
pkgdesc="VBI capture and decoding library"
arch=('x86_64')
url="http://zapping.sourceforge.net/cgi-bin/view/ZVBI/WebHome"
license=(
    'GPL-2.0-or-later'
    'LGPL-2.1-or-later'
)
depends=(
    'libpng'
    'libx11'
)
makedepends=('git')
source=(git+ssh://git@github.com/zapping-vbi/zvbi.git#tag=5169a428d51c3ae8ff7b0897e8a687d8e05e37b5)
sha256sums=(632b990f36d283084d51c90d2b23dc1f297725973e75591b3637c9751c1aa90d)

prepare() {
    cd ${pkgname}

    NOCONFIGURE=1 ./autogen.sh
}

build() {
    cd ${pkgname}

    local configure_args=(
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}

    make DESTDIR=${pkgdir} install
}

pkgname=(
    libwpe
    libwpe-docs
)
pkgbase=libwpe
pkgver=1.16.3
pkgrel=1
pkgdesc="General-purpose library for WPE WebKit"
arch=('x86_64')
url="https://wpewebkit.org"
license=('BSD-2-Clause')
depends=(
    'gcc-libs'
    'glibc'
    'libglvnd'
    'libxkbcommon'
)
makedepends=(
    'clang'
    'git'
    'llvm'
    'mesa'
    'meson'
    'python-hotdoc'
)
source=(git+ssh://git@github.com/WebPlatformForEmbedded/libwpe#tag=${pkgver})
sha256sums=(7460a66ee7ac8d946fd4b73ec28890bfc24f7383d6ef3dacd0cc11cc586c694c)

build() {
    cd ${pkgbase}

    local meson_args=(
        -D build-docs=true
    )

    ${meson_options} "${meson_args[@]}"

    ${meson_build}
}

package_libwpe() {
    cd ${pkgbase}

    ${meson_install} ${pkgdir}

    _pick doc ${pkgdir}/usr/share/doc
}

package_libwpe-docs() {
    pkgdesc+=" (documentation)"
    depends=()

    mv doc/* ${pkgdir}
}

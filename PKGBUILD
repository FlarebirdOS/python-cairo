pkgname=(
    python-cairo
    python-cairo-docs
)
pkgbase=python-cairo
pkgver=1.28.0
pkgrel=1
pkgdesc="Python bindings for the cairo graphics library"
arch=('x86_64')
url="https://pycairo.readthedocs.io/en/latest"
license=('LGPL-2.1-or-later')
depends=(
    'cairo'
    'python'
)
makedepends=(
    'meson'
    'python-sphinx'
    'python-sphinx_rtd_theme'
)
source=(https://github.com/pygobject/pycairo/releases/download/v${pkgver}/pycairo-${pkgver}.tar.gz)
sha256sums=(26ec5c6126781eb167089a123919f87baa2740da2cca9098be8b3a6b91cc5fbc)

build() {
    cd pycairo-${pkgver}

    local meson_args=(
    )

    ${meson_options} "${meson_args[@]}"

    ${meson_build}
}

package_python-cairo() {
    cd pycairo-${pkgver}

    ${meson_install} ${pkgdir}

    # compile Python bytecode
    python3 -m compileall -d /usr/lib64 ${pkgdir}/usr/lib64
    python3 -O -m compileall -d /usr/lib64 ${pkgdir}/usr/lib64
}

package_python-cairo-docs() {
    pkgdesc="Developer documentation for Pycairo"

    cd pycairo-${pkgver}

    python3 -m sphinx -b html docs ${pkgdir}/usr/share/doc/pycairo/html
    rm -r ${pkgdir}/usr/share/doc/pycairo/html/.doctrees
}

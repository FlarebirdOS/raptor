pkgname=raptor
pkgver=2.0.16
pkgrel=1
pkgdesc="A C library that parses RDF/XML/N-Triples into RDF triples"
arch=('x86_64')
url="https://librdf.org/raptor"
license=("Apache-2.0 OR GPL-2.0-or-later OR LGPL-2.1-or-later")
depends=(
    'curl'
    'glibc'
    'icu'
    'libxml2'
    'libxslt'
)
makedepends=('gtk-doc')
source=(https://librdf.org/dist/source/${pkgname}2-${pkgver}.tar.gz
    raptor-2.0.15-libxml2-2.11.patch)
sha256sums=(089db78d7ac982354bdbf39d973baf09581e6904ac4c92a98c5caadb3de44680
    c59afe24b4e330b9e2e3ad0806b916109c82330d6544ffe44a4d69dad54b3100)

prepare() {
    cd ${pkgname}2-${pkgver}

    patch -Np1 -i ${srcdir}/raptor-2.0.15-libxml2-2.11.patch

    autoreconf -fiv
}

build() {
    cd ${pkgname}2-${pkgver}

    local configure_args=(
        --disable-static
        --with-icu-config=/usr/bin/icu-config
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}2-${pkgver}

    make DESTDIR=${pkgdir} install
}

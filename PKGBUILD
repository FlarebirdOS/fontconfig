pkgname=fontconfig
pkgver=2.17.1
pkgrel=1
pkgdesc="Library for configuring and customizing font access"
arch=('x86_64')
url="https://www.freedesktop.org/wiki/Software/fontconfig/"
license=(
    'HPND'
    'Unicode-DFS-2016'
)
depends=(
    'bash'
    'expat'
    'freetype2'
    'glibc'
)
makedepends=('gperf')
backup=(etc/fonts/fonts.conf)
install=${pkgname}.install
source=(https://gitlab.freedesktop.org/api/v4/projects/890/packages/generic/fontconfig/${pkgver}/${pkgname}-${pkgver}.tar.xz
    fontconfig.hook)
sha256sums=(9f5cae93f4fffc1fbc05ae99cdfc708cd60dfd6612ffc0512827025c026fa541
    c2c626da545f1a984b993ed470822dfc3ef9f29f31c0e1b04c3eaeffc9609d60)

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        --sysconfdir=/etc
        --localstatedir=/var
        --disable-docs
        --docdir=/usr/share/doc/${pkgname}-${pkgver}
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install

    install -vm644 fc-*/*.1         -Dt ${pkgdir}/usr/share/man/man1
    install -vm644 doc/*.3          -Dt ${pkgdir}/usr/share/man/man3
    install -vm644 doc/fonts-conf.5 -Dt ${pkgdir}/usr/share/man/man5
    install -vm644 doc/*.{pdf,sgml,txt,html} -Dt ${pkgdir}/usr/share/doc/${pkgname}-${pkgver}

    install -Dm644 ${srcdir}/fontconfig.hook -t ${pkgdir}/usr/share/libalpm/hooks
}

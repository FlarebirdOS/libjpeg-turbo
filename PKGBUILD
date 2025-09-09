pkgname=libjpeg-turbo
pkgver=3.0.1
pkgrel=1
pkgdesc="JPEG image codec with accelerated baseline compression and decompression"
arch=('x86_64')
url="https://libjpeg-turbo.org"
license=(
    'BSD-3-Clause'
    'IJG'
)
depends=('glibc')
makedepends=(
    'cmake'
    'ninja'
    'nasm'
)
source=(https://downloads.sourceforge.net/${pkgname}/${pkgname}-${pkgver}.tar.gz)
sha256sums=(22429507714ae147b3acacd299e82099fce5d9f456882fc28e252e4579ba2a75)

build() {
	cd ${pkgname}-${pkgver}

    local cmake_args=(
        -B flarebird-build
        -G Ninja
        -D CMAKE_BUILD_TYPE=RELEASE
        -D CMAKE_INSTALL_PREFIX=/usr
        -D CMAKE_INSTALL_DEFAULT_LIBDIR=lib64
        -D ENABLE_STATIC=FALSE
        -D CMAKE_POLICY_VERSION_MINIMUM=3.5
        -D CMAKE_SKIP_INSTALL_RPATH=ON
        -D CMAKE_INSTALL_DOCDIR=/usr/share/doc/${pkgname}-${pkgver}
        -D WITH_JPEG8=ON
        -W no-dev
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
	cd ${pkgname}-${pkgver}

	DESTDIR=${pkgdir} cmake --install flarebird-build
}

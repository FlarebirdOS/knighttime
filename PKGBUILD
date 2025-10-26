pkgname=knighttime
pkgver=6.5.0
pkgrel=1
pkgdesc="Helpers for scheduling the dark-light cycle"
arch=('x86_64')
url="https://kde.org/plasma-desktop/"
license=('LGPL-2.0-or-later')
groups=('plasma')
depends=(
    'gcc-libs'
    'glibc'
    'kconfig'
    'kcoreaddons'
    'kdbusaddons'
    'kholidays'
    'qt6-qtbase'
    'qt6-qtpositioning'
)
makedepends=(
    'cmake'
    'extra-cmake-modules'
    'ki18n'
    'qt6-qttools'
)
source=(https://download.kde.org/stable/plasma/${pkgver}/${pkgname}-${pkgver}.tar.xz)
sha256sums=(ac7af168a01ca19bfc71c849d758723dd81c1f1cfe4c7b3c8a36021ad5d1baaf)

build() {
    cd ${pkgname}-${pkgver}

    local cmake_args=(
        -B flarebird-build
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D KDE_INSTALL_LIBDIR=lib64
        -D KDE_INSTALL_LIBEXECDIR=libexec
        -D BUILD_TESTING=OFF
        -W no-dev
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}

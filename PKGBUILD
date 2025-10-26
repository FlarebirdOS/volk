pkgname=volk
pkgver=1.4.328.1
pkgrel=1
pkgdesc="Meta loader for Vulkan API"
url="https://github.com/zeux/volk"
arch=('x86_64')
license=('MIT')
groups=('vulkan-devel')
makedepends=(
    'cmake'
    'git'
    'ninja'
    'vulkan-headers'
)
# We are producing static libraries
options=('!lto')
source=(git+ssh://git@github.com/zeux/volk#tag=vulkan-sdk-${pkgver})
sha256sums=(50284ed01ec612c268e8f7605f2103ad2efc22aed68845633d698f24cbc00e29)

build() {
    cd ${pkgname}

    local cmake_args=(
        -B flarebird-build
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D CMAKE_INSTALL_LIBDIR=lib64
        -D CMAKE_SKIP_INSTALL_RPATH=ON
        -D VOLK_INSTALL=ON
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}

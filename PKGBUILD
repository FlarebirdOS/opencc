pkgname=opencc
pkgver=1.1.8
pkgrel=1
pkgdesc="Library for Open Chinese Convert"
arch=('x86_64')
url="https://github.com/BYVoid/OpenCC"
license=('Apache')
depends=('marisa')
makedepends=(
    'git'
    'chrpath'
    'cmake'
    'darts'
    'gettext'
    'python-pybind11'
    'python-setuptools'
    'python-wheel'
    'rapidjson'
    'tclap'
)
source=(git+ssh://git@github.com/BYVoid/OpenCC.git#tag=ver.${pkgver}
    opencc-fixes-cmake.patch
    opencc-fixes-cmake-vars.patch
    opencc-fixes-compile.patch
    opencc-fixes-crash.patch)
sha256sums=(8ed3641c6299c57abeb6944976d48a283a9cc3f82e622b0c75238b7abc339f82
    370c929ff86cc8e6aa1253bc0dc65fb375a70cd9bf3db3a392e85caa331b0c7f
    63632bc6f67dc4fe853b55dce158c914029515f2d68512ff2e2a9db75859d5d2
    45a9499fa5a5d8630b5d847905f59364174725e4a2c51b5718186fa48d5be326
    97bc2e989cdfcbc75028aefe5bc1b7d267e40a3e1ace673e21b4a51c9cd939d8)

prepare() {
    cd OpenCC

    rm -r deps

    patch -Np1 -i ${srcdir}/opencc-fixes-cmake.patch
    patch -Np1 -i ${srcdir}/opencc-fixes-cmake-vars.patch
    patch -Np1 -i ${srcdir}/opencc-fixes-compile.patch
    patch -Np1 -i ${srcdir}/opencc-fixes-crash.patch
}

build() {
    cd OpenCC

    local cmake_args=(
        -B flarebird-build
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D BUILD_SHARED_LIBS=ON
        -D BUILD_DOCUMENTATION:BOOL=OFF
        -D BUILD_PYTHON:BOOL=ON
        -D USE_SYSTEM_MARISA:BOOL=ON
        -D USE_SYSTEM_PYBIND11:BOOL=ON
        -D USE_SYSTEM_RAPIDJSON:BOOL=ON
        -D USE_SYSTEM_TCLAP:BOOL=ON
        -D USE_SYSTEM_DARTS:BOOL=ON
        -D ENABLE_GTEST:BOOL=OFF
        -W no-dev
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd OpenCC

    DESTDIR=${pkgdir} cmake --install flarebird-build

    sed -i 's|libdir=lib64|libdir=/usr/lib64|g' ${pkgdir}/usr/lib64/pkgconfig/opencc.pc
}

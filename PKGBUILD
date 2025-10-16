pkgname=bpf
pkgver=6.16.3
pkgrel=1
pkgdesc="BPF tools"
arch=('x86_64')
url="https://www.kernel.org"
license=('GPL-2.0-only')
depends=(
    'binutils'
    'glibc'
    'libelf'
    'libcap'
    'llvm-libs'
    'readline'
    'zlib'
    'zstd'
)
makedepends=('python-docutils')
source=(https://cdn.kernel.org/pub/linux/kernel/v6.x/linux-${pkgver}.tar.xz)
sha256sums=(80439ba055c12f541abf44b8fc3c9b825a8f42fc25ce67462ec7e556c5790b85)

build() {
    cd linux-${pkgver}/tools/bpf

    # doesn't compile when we don't first compile bpftool in its own directory and
    # man pages require to be also launch from the subdirectory
    make CC="${CHOST}-gcc" -C bpftool all doc

    # runqslower, require kernel binary path to build, skip it
    make CC="${CHOST}-gcc" -W runqslower
}

package() {
    cd linux-${pkgver}/tools/bpf

    # skip runsqlower until disabled in build
    make DESTDIR=${pkgdir} -W runqslower_install install prefix=/usr

    # install man pages
    make DESTDIR=${pkgdir} -C bpftool prefix=/usr/share doc-install
}

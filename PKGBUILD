# Maintainer: remote.it <support@remote.it>
#
# remote.it ScreenView: remote.it's own Arch package, downloaded from its release, checked against its SHA-256 and
# repackaged unchanged. Nothing is compiled.
pkgname=remoteit-screenview-bin
_pkgname=remoteit-screenview
# the release's VERSION (its tag is v$_version); pacman's version has no "-", as the release package's: 3.0.2-rc1 is
# 3.0.2rc1
_version=3.0.4
pkgver=3.0.4
pkgrel=1
pkgdesc="remote.it ScreenView: see and control this machine's screen from a browser (a service on loopback, 127.0.0.1:7791)"
arch=('x86_64' 'aarch64')
url="https://remote.it"
license=('LicenseRef-Proprietary')
depends=('glibc' 'systemd' 'sh')
optdepends=('remoteit: reach ScreenView from anywhere through remote.it'
	'v4l2loopback-dkms: the virtual camera (Local Camera - Use As Remote Camera), with the kernel headers'
	'v4l2loopback-utils: v4l2loopback-ctl, a camera device where v4l2loopback is already loaded for others'
	'libglvnd: EGL and GLES for the GPU readback of the screen')
# the release package's name too, and the JPEG ScreenView's (as the release package replaces it)
provides=("${_pkgname}=${pkgver}" 'screenview')
conflicts=("${_pkgname}" 'screenview')
backup=('etc/default/remoteit-screenview')
options=('!strip' '!debug')
install=remoteit-screenview.install
_rel="https://github.com/remoteit/remoteit-screenview-bin/releases/download/v${_version}"
source=('LICENSE')
source_x86_64=("${_rel}/${_pkgname}-${pkgver}-1-x86_64.pkg.tar.zst")
source_aarch64=("${_rel}/${_pkgname}-${pkgver}-1-aarch64.pkg.tar.zst")
noextract=("${_pkgname}-${pkgver}-1-x86_64.pkg.tar.zst" "${_pkgname}-${pkgver}-1-aarch64.pkg.tar.zst")
sha256sums=('f06418d64b599a16470f7e4fa2617b4b9ed7e0dd2ec38d04772fec67b0b87283')
sha256sums_x86_64=('cccff1cfc801fd77fcf31bfe0e6c5b7dbe7d092e3c7c9a15758a943999b1cc9e')
sha256sums_aarch64=('fe7e25b9140ff20884db79a2effeb55ed8d30a5142374250a09b72d1ec4f610f')

package() {
	# the package's files as they are; pacman's own metadata is made again for this package (the scriptlets are the
	# .install)
	bsdtar -xpf "${srcdir}/${_pkgname}-${pkgver}-1-${CARCH}.pkg.tar.zst" -C "${pkgdir}" \
		--exclude '.PKGINFO' --exclude '.BUILDINFO' --exclude '.MTREE' --exclude '.INSTALL'
	install -Dm644 LICENSE "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
}

maintainer="Codé Pona <star_tracker@protonmai.com>"
pkgname=linux-homelearn-hl105
pkgver=7.3.8
pkgrel=0
pkgdesc="Mainline kernel for the homelearn HL105 (Rockchip RK3288W)"
arch="armv7"
_carch="arm"
_flavor="${pkgname#linux-}"
url="https://kernel.org"
license="GPL-2.0-only"
options="!strip !check !tracedeps
	pmb:cross-native"
depends="kmod"
makedepends="
	bison
	clang
	elfutils-dev
	findutils
	flex
	gzip
	linux-headers
	lld
	llvm
	openssl-dev
	pahole
	perl
	postmarketos-installkernel
	python3
	xz
	zstd
"

# Source
_config="config-$_flavor.$CARCH"
case $pkgver in
	*.*.*)	_kernver=${pkgver%.0};;
	*.*)	_kernver=$pkgver;;
esac
source="
	https://cdn.kernel.org/pub/linux/kernel/v${_kernver%%.*}.x/linux-$_kernver.tar.xz
	0001-dt-bindings-bluetooth-add-brcm-bcm4339-bt.patch
	0002-bluetooth-hci_bcm-add-brcm-bcm4339-bt-OF-match.patch
	0003-mmc-dw_mmc-force-synchronous-probe-on-RK3288.patch
	0004-drm-panel-add-HL105-MIPI-DSI-panel-driver.patch
	0005-input-touchscreen-wacom_i2c-add-OF-match-and-touchscreen-helpers.patch
	0006-ASoC-rt5670-DMIC1-data-pin-and-ADC-clock-DAPM-routes.patch
	0007-arm-dts-rockchip-add-rk3288-hl105.patch
	0008-arm-rockchip-add-HL105-board-boot-workarounds.patch
	0009-arm-rockchip-hl105-enable-PMIC-rails-early.patch
	0010-arm-dts-rockchip-hl105-fix-backlight-and-audio-io.patch
	$_config
	logo_hl105_clut224.ppm
"
builddir="$srcdir/linux-$_kernver"

prepare() {
	default_prepare
	cp "$srcdir/$_config" .config
	cp "$srcdir/logo_hl105_clut224.ppm" drivers/video/logo/logo_hl105_clut224.ppm
}

build() {
	unset LDFLAGS
	make ARCH="$_carch" LLVM=1 \
		KBUILD_BUILD_VERSION="$((pkgrel + 1 ))-$_flavor"
}

package() {
	mkdir -p "$pkgdir"/boot

	make zinstall modules_install dtbs_install \
		ARCH="$_carch" \
		LLVM=1 \
		INSTALL_PATH="$pkgdir"/boot/ \
		INSTALL_MOD_PATH="$pkgdir"/usr \
		INSTALL_MOD_STRIP=1 \
		INSTALL_DTBS_PATH="$pkgdir"/boot/dtbs
	rm -f "$pkgdir"/usr/lib/modules/*/build \
		"$pkgdir"/usr/lib/modules/*/source

	install -D "$builddir"/include/config/kernel.release \
		"$pkgdir"/usr/share/kernel/"$_flavor"/kernel.release
}

sha512sums="
0cd5712702e22cd123864b41c585f70f20ad02c3439b0a35fb29097b8b54e9426f8431ce254ffefcf6a67f0a82c4916267dac587fca595d0c5675017cd271f4d  linux-7.3.8.tar.xz
b81ba1635a189b77d19fe5dc6fc55f87b08db79466bdc9136b832dddaedf8181faf5ce1ba7da69c4404ccb06a010595f6cb76e449704a4076d3a839118bb87ab  0001-dt-bindings-bluetooth-add-brcm-bcm4339-bt.patch
e636f81c6f2826cbf981f78e7c6578b25d878b0b5c40aa4e342b32dec296d91adff42ddec49090783555fd57b9a6228dd8e7f8eb65a42050f95c38e76194de22  0002-bluetooth-hci_bcm-add-brcm-bcm4339-bt-OF-match.patch
5b45879ac5c95af7647460f54400aec5250e25b159a1d3a9aeaa077055749474fc46b93089d22bba4846e520562c4044c293f6621c0d558b4467fc95ba2f14df  0003-mmc-dw_mmc-force-synchronous-probe-on-RK3288.patch
a81f497f476b7bfe909ba537980926ab961404ed8eb193404c034272c0681405700459c585808a676ad0d4984bfd06b843d8ff5e97548b08a743676041b2168e  0004-drm-panel-add-HL105-MIPI-DSI-panel-driver.patch
4425d01f93af6b1243474058db9b4613ef3675a021380ab6da142f2955cfa66c7fc4c731f83202a4fd227c420f48ec0a5c3ac9670f96677847e76e36ba6a50e0  0005-input-touchscreen-wacom_i2c-add-OF-match-and-touchscreen-helpers.patch
f5d432a709b0a9be43cc248f7826729c9a00c63e01e6a992e3b15b54ae9b4e8f28ebb8432df80945a174e7bef174227be87ddb07f8cd5e2eb5532afd99de14c5  0006-ASoC-rt5670-DMIC1-data-pin-and-ADC-clock-DAPM-routes.patch
a1e8d6e63ac0ce1345f9fb4f8143f2c5109b25fa09d7b0e26c39501513541f29f6df572794db46803782356f8d412c1d0ac769fbe854e48b2cdd3501a1813291  0007-arm-dts-rockchip-add-rk3288-hl105.patch
cfc7e1d54a6aacb6777d23275678a77c06d12097db2a975c382b61234af93e195e1cba749c404097ad0896a9e7631fa1b97d8148bd507a3598f372d6ef4bafe2  0008-arm-rockchip-add-HL105-board-boot-workarounds.patch
1410d6dc1166ebc5dc7ea32cdaeb46d48376ffc53112f0007b4cca6ac96cf50fa43e9f24fbbc6bd09c2c3e34d570862f1bc7deb0f4a9ae552a732d3b46c58039  0009-arm-rockchip-hl105-enable-PMIC-rails-early.patch
606cf47d886b33655e50326412e649ae4f2619e91c7b10b7c1d0277793a64a95c4a033f41e7fe944ada0610202627248d73a293fb32a3fb0156441468cfc3517  0010-arm-dts-rockchip-hl105-fix-backlight-and-audio-io.patch
38c830d0741d569bb3658fd0f1ba0edcd1cc1da2efb2010bf20b77775977bca64d4dd2943b7dfdcaf5c4fa5a0f13afe461ebf168c092f539e3f3bbe2ae828142  config-homelearn-hl105.armv7
801058e93b4d65143e83659f45b6206a611ab62a25f541ef860661372c60ec2496f450a08dfd77ce52a1610dbbc25432082bcc5aa00c6fd1c53d324582f4a523  logo_hl105_clut224.ppm
"

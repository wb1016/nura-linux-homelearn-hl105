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
"
builddir="$srcdir/linux-$_kernver"

prepare() {
	default_prepare
	cp "$srcdir/$_config" .config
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
cacd63e7944508200fbbaa074e7de08c51c7c236b6831b089aebf4d98309d3c3cd3a8fb37628a6417c9e21b03c4572caa759c8dec773cf9b7ba59b8461943f88  0001-dt-bindings-bluetooth-add-brcm-bcm4339-bt.patch
b3f3ab42fb1cea9b7022bf7c69f01e3388dc92fdc7a0e295dc2f36c87fd7c7dc1a2322b537d961aa93542d8745bf1bb27c6b41492d483631a6171147e9c1d44e  0002-bluetooth-hci_bcm-add-brcm-bcm4339-bt-OF-match.patch
3114526cdce25e5f258daaa36152c20c33f99a89d9be751d5d4e0f04a0d199c29d585d055b901ca67dfec5a139a58be4b26832bbb09ce2dc8f09de5437049a39  0003-mmc-dw_mmc-force-synchronous-probe-on-RK3288.patch
a662a69fc8995955719b8de1cf9eb8796ec86dd850220cfeeab0d7d7ebfdc07471c7492296fef408002f6f09ebeb21a2b2b6cfbceaa38a6cab62508863ff7666  0004-drm-panel-add-HL105-MIPI-DSI-panel-driver.patch
4425d01f93af6b1243474058db9b4613ef3675a021380ab6da142f2955cfa66c7fc4c731f83202a4fd227c420f48ec0a5c3ac9670f96677847e76e36ba6a50e0  0005-input-touchscreen-wacom_i2c-add-OF-match-and-touchscreen-helpers.patch
f5d432a709b0a9be43cc248f7826729c9a00c63e01e6a992e3b15b54ae9b4e8f28ebb8432df80945a174e7bef174227be87ddb07f8cd5e2eb5532afd99de14c5  0006-ASoC-rt5670-DMIC1-data-pin-and-ADC-clock-DAPM-routes.patch
a1e8d6e63ac0ce1345f9fb4f8143f2c5109b25fa09d7b0e26c39501513541f29f6df572794db46803782356f8d412c1d0ac769fbe854e48b2cdd3501a1813291  0007-arm-dts-rockchip-add-rk3288-hl105.patch
8a90613f7a3c487d67be4291a0792b480ad40509e8b1260fcce9bdca8e42700ac15e6cec4ab16550c9e21ce8a69357ce184fcfe2e08d8e1dc63fc12c21ca1e79  0008-arm-rockchip-add-HL105-board-boot-workarounds.patch
d1b70221d5a83ac484caac3558aeb5aebcae9b50f7b59b81d5b7e08e1c0007cf581dd73dd56c527c965a3a01464eed1febac3abd2cce75cc551a4721b20c6e91  0009-arm-rockchip-hl105-enable-PMIC-rails-early.patch
4e03ac93288a78f5f11448bb7e96d731f0be01fbe0eb244767b1a5f9c9ae03681d9d10b31258604179c09a36c1554d42803433ff9c74fbc99f6be6bfac8dbb0e  0010-arm-dts-rockchip-hl105-fix-backlight-and-audio-io.patch
75384a4eb5225d223a240314ad12ed47117ca16460ab4b21b9cfc9a690d98ce03b380edea5732418dfdddf0599198eea2438bb67457c73f4faafd431b21f4150  config-homelearn-hl105.armv7
"

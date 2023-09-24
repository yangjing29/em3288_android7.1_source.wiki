**Build the source:**

uboot:

    # cd u-boot/
    # make rk3288_secure_defconfig
    # ./mkv7.sh

kernel:

    # cd kernel/
    # make ARCH=arm rockchip_defconfig
    # make ARCH=arm rk3288-evb-android-act8846-lvds.img

android:

    # source build/envsetup.sh	
    # lunch	(Choose rk3288-userdebug)
    # make -j8
    # ./mkimage.sh
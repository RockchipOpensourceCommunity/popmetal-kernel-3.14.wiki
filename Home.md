Welcome to the popmetal-kernel-3.14 wiki!

Note:
    There are four branch:

       popmetal-android-kernel-3.14: experimental support android.

       popmetal-ubuntu-kernel-3.14: old version for linux system, will be deprecated

       popmetal-ubuntu: new version for linux system.

       popmetal-ubuntu-video: temp branch for vpu video demo

               Tested video with: https://github.com/opensourcechipspark/rk_ffmpeg_linux.git
 
Build:

    export CROSS_COMPILE=/path/to/your/toolchain/...

    make rockchip_defconfig

    //make rockboard.img(old version)
    make rk3288-popmetal.img

    then will generate resource.img and kernel.img.

    resource.img: contains rockboad.dtb.

    kernel.img: kernel Image

or you can also do like that:

    export CROSS_COMPILE=/path/to/your/toolchain/...

    make rockchip_defconfig

    make zImage

    make rk3288-popmetal.dtb

    cat arch/arm/boot/zImage arch/arm/boot/dts/rk3288-popmetal.dtb > arch/arm/boot/kernel

    ./mkkrnlimg arch/arm/boot/kernel kernel.img
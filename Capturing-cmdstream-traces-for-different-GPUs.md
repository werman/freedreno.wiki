The idea is to chroot into an environment with the driver that supports the GPU we want to trace, and then use `libwrapfake.so` to spoof GPU id and to prevent cmdstreams from being submitted to HW.

This example uses Pixel 3 (Adreno 630) running Android 11 and the goal is to capture a cmdstream for Adreno 540 which is used by Pixel 2. With minor changes it should be applicable for other devices/drivers.

1) Download the latest factory image for a device which has a GPU you want, images of Pixel devices should work well - https://developers.google.com/android/images

2) Unpack `system.img` and `vendor.img` from the archive.

3) Unpack `system.img` and `vendor.img` themselves, for this you may need https://github.com/nlitsme/extfstools

```
ext2rd -l system.img ./:system
ext2rd -l vendor.img ./:vendor
```

4) Create a folder, into which you will chroot, somewhere on your device and push `vendor/` and `system/*` there

```
adb root
adb shell mkdir /some/path/pixel-2-root/
adb push vendor /some/path/pixel-2-root/
adb push system/* /some/path/pixel-2-root/
```

5) Go to the `/some/path/pixel-2-root/`

```
ln -s /system/bin/ bin

mkdir sys
mkdir dev
mkdir proc
mkdir testing

mount --rbind /sys sys/
mount --rbind /dev dev/
mount --rbind /proc proc/

# sdcard is necessary for libwrapfake to dump .rd
mkdir sdcard

# In newer Android libraries reside in apex files and are mounted upon boot.
# It is non-trivial to get shared libs themselves from a factory image,
# so it is easier to use the ones already existing in the system.
cp -r /apex .

cp -r /linkerconfig .

chroot .

# This is driver dependent! Linker loads gralloc using the current device's gralloc name.
ln -s /vendor/lib64/hw/gralloc.msm8998.so /vendor/lib64/hw/gralloc.sdm845.so

WRAP_GPU_ID=540.0 WRAP_GMEM_SIZE=0x100000 LD_PRELOAD=/path/to/libwrapfake.so some_binary
```

If something goes wrong use `strace` and/or debug linker with `export LD_DEBUG=3` and `logcat -s linker`
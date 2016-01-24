**AspeQt for Android** was tested and works on all my devices running 
Lollipop (5.0.1), KitKat (4.4.2) and JellyBean (4.2.2).

* I've decided to remove support for Prolific PL2303 (may work on it in the 
  future versions if someone will ask for it) therefore converters based 
  on FT232 chips are not only recommended, but required to use this software.

* I've added an initial implementation of software command frame
  detection which should work with anything @19200bps and is also
  behaving very nicely with non-standard speeds and Pokey divisor 
  set eg. to 6 or 5.

* Try it also with "use high speed executable loader" option turned on ;)

<p align="center">
<img src="https://lh3.googleusercontent.com/jdyF3W2RP7jZV3VXT7YsEWWhN6NXSbL9SSIjXagOKlCwUBAr72WXzvV_8zmoFycrQARm=h310">
</p> 

In this port I'm using slightly modified and absolutely great 
[usb-serial-for-android] (https://github.com/greblus/usb-serial-for-android) driver.

**SOFT command frame detection is now set as default method when AspeQt is 
started first time.**

Previous version with ftd2xx Java driver is still available [here.](https://github.com/greblus/aspeqt/tree/ftd2xx)

## Downloads

**AspeQt** is available through [Google Play Store](https://play.google.com/store/search?q=aspeqt).

All releases (including previous ones) are available [here](https://github.com/greblus/aspeqt/releases).

**Lastest compiled apk is always [here](https://github.com/greblus/aspeqt/raw/android/android/apk/aspeqt.apk
).**
And of course all apk files which were uploaded to android/apk can be found in the repo (there is a "Browse Files" button which will show you a snapshot of the repository at a time of the particular commit).

## What doesn't work yet?

- Loading atr files stalls occassionally in DSR handshaking mode.
  Haven't noticed it in SOFT mode. Hopefully Will fix it soon.

## What's necessary to use it:

1. Android device with USB Host Support.
   Check USB Host Support with [this tool](https://play.google.com/store/apps/details?id=eu.chainfire.usbhostdiagnostics).
2. OTG cable.
3. Sio2PC-USB converter. I recommend [this one made by Lotharek](http://lotharek.pl/product.php?pid=98
). 
4. AspeQt for Android should work on anything starting from 3.1. I've tested it on Lark FreeMe 8" Android 4.2.2 tablet, 
   Kazam 345 & Kazam Tornado phones with KitKat 4.4, Lenovo Tab 2 A10-70L and Lenovo  
   Tab 2 A7 tablets with Lollipop 5.0.1 
5. **No root necessary.**
6. **No drivers necessary**. [usb-serial-for-android] (https://github.com/greblus/usb-serial-for-android) java driver is in the package. 
7. After you connect the SIO2PC-USB to your Android device it'll automatically launch AspeQt. If you have SIO2PC-USB from Lotharek, select SOFT or DSR flow control method and set speed to 19200bps first, to see if it works at all. Feel free to experiment with higher speeds and Pokey divisors (HiSpeed OS, SDX or Qmeg is required for fast SIO routines). 

**Alternatively (on an unmodified Atari) it's enough to mount the folder with xex files and copy these two files: $boot.bin and picodos.sys which can be dowloaded from here**: 

https://github.com/greblus/aspeqt/tree/android/%24bootpic

This way, all xex files, e.g. just downloaded from the internet on your mobile or tablet) to some mounted folder eg. Download/Atari can be nicely loaded in high speed using MyPicoDos. All you have to do is to boot your Atari from this folder. 

Speed greatly depends on your CPU possibilities and I/O performance, but Pokey divisor 6 works nicely on dual core 1.2GHz RK3066.

[Videos of AspeQt on Android](https://www.youtube.com/watch?v=GEkwZM_Cr_M&list=PL_0_k9JuZLPiox8zAklF3qvG3SbsZ08g8
)

## Summary

AspeQt emulates Atari SIO peripherals when connected to an Atari 8-bit computer with 
an SIO2PC cable. In that respect it's similar to programs like APE and Atari810. 
The main difference is that it's free (unlike APE) and it's cross-platform (unlike 
Atari810 and APE).

## License (see license.txt file for more details)

Original code up to version 0.6.0 Copyright 2009 by Fatih Aygün. 
Updates since v0.6.0 Copyright 2012 by Ray Ataergin.
Android port of aspeqt-1.0.0.Preview_6 by Wiktor Grebla.

You can freely copy, use, modify and distribute it under the GPL 2.0
license. Please see license.txt for details.

Qt libraries: Copyright by The Qt Company. Used in this package under LGPL 2.0 license.

usb-serial-for-Android with support for FTDI chips is based on this project: 
https://github.com/mik3y/usb-serial-for-android

Silk Icons: Copyright by Mark James (famfamfam.com).
Used in this package under Creative Commons Attribution 3.0 license.

Additional Icons by Oxygen Team. Used in this package under Creative Commons 
Attribution-ShareAlike 3.0 license.

AtariSIO Linux kernel module and high speed code used in the EXE loader.
Copyright Matthias Reichl <hias@horus.com>. Used in this package under GPL 2.0 
license.

Atascii Fonts by Mark Simonson (http://members.bitstream.net/~marksim/atarimac).
Used in this package under Freeware License.

Simple Filedialog for Android:
http://www.scorchworks.com/Blog/simple-file-dialog-for-android-applications/

## Contact concerning this Android port:

Wiktor Grebla: greblus@gmail.com   

## SIO2PC-USB adapters:

For SIO2PC-USB hardware purchase visit: www.lotharek.pl or:  http://www.atari8warez.com/

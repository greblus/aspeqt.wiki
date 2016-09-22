
AspeQt emulates Atari SIO peripherals and in that respect it's similar to programs 
like APE and Atari810. On the Android it can work with two types of serial interfaces: 
SIO2PC-USB through an FTDI adapter (full USB OTG support is required for it to work), 
or SIO2BT by means of an SIO2BT dongle and this one should be supported by the 
majority of modern mobile devices.

##SIO2PC-USB 

* Software command frame detection (SOFT - default handshake method) should 
  work with anything @19200bps and is also [behaving very nicely](https://greblus.files.wordpress.com/2016/09/sio2pc_speed_test.jpg) with non-standard 
  speeds and Pokey divisor set eg. to 0 or 1 (SOFT mode works faster).

* Try also binary files loading with the "use high speed executable loader" option turned on ;)

![AspeQt on Lenovo Tab2 A7](https://greblus.files.wordpress.com/2016/02/aspeqt.png?w=630)

In this port I'm using slightly modified and absolutely great 
[usb-serial-for-android] (https://github.com/greblus/usb-serial-for-android) driver.

**SOFT command frame detection is a default handshake method when AspeQt is 
started first time.**

Previous version with ftd2xx Java driver is still available [here.](https://github.com/greblus/aspeqt/tree/ftd2xx)

##SIO2BT

My favourite SIO2BT devices are available from [Marcin "The Montezuma" Sochacki](https://www.facebook.com/Sio2bt/)
but you can build your own following [this simple diagram](http://atarionline.pl/cn/data/upimages/bluetooth_03.jpg).

**U1MB with latest (September 2016) [PBI BIOS](http://atari8.co.uk/firmware/) supports higher baudrates, up to 56700 bps and SIO2BT can work with an unmodified ATARI OS.**

Perform pairing of your Android device with SIO2BT dongle and make sure that the name of your device is SIO2BTsomething,
because AspeQt will connect to the first device found which name starts with SIO2BT.

On an unmodified Atari SIO2BT requires a [special loader](http://abbuc.de/~montezuma/SIO2BT.zip) or modified OS (with ACK timeout increased).

Speed can be configured with [BTCONFIG](http://www.mr-atari.com/MyBIOS/BTCONFIG.XEX) by Mr Atari, or
[BTCFG](http://atariage.com/forums/index.php?app=core&module=attach&section=attach&attach_id=468608) by FJC.

## Downloads

**AspeQt** is available through [Google Play Store](https://play.google.com/store/search?q=aspeqt).

All releases (including previous ones) are available [here](https://github.com/greblus/aspeqt/releases).

**Latest compiled apk is always [here](https://github.com/greblus/aspeqt/raw/android/android/apk/aspeqt.apk
).**
And of course all apk files which were uploaded to android/apk can be found in the repo (there is a "Browse Files" button which will show you a snapshot of the repository at a time of the particular commit).

## What's necessary:

## SIO2PC-USB:
1. Android device with USB Host Support.
   Check USB Host Support with [this tool](https://play.google.com/store/apps/details?id=eu.chainfire.usbhostdiagnostics).
2. OTG cable.
3. Sio2PC-USB converter. I recommend [this one made by Lotharek](http://lotharek.pl/product.php?pid=98
). 
4. AspeQt for Android requires minimum API >=17 which is 4.0.3 (Ice Cream Sandwich). I've tested it on Lark FreeMe 8" Android 4.2.2 tablet, Kazam 345 & Kazam Tornado phones with KitKat 4.4, Lenovo Tab 2 A10-70L and Lenovo Tab 2 A7 tablets with Lollipop 5.0.1. 
5. **No root necessary.**
6. **No drivers necessary**. [usb-serial-for-android] (https://github.com/greblus/usb-serial-for-android) java driver is in the package. 
7. When you connect SIO2PC-USB to your Android device it'll automatically launch AspeQt. If you have SIO2PC-USB from Lotharek, select SOFT or DSR flow control method and set speed to 19200bps first, to see if it works at all. Feel free to experiment with higher speeds and Pokey divisors (HiSpeed OS, SDX or Qmeg is required for fast SIO routines). 

**Alternatively, on an unmodified Atari it's enough to mount a folder with your xex files and copy there these two files: $boot.bin and picodos.sys which can be dowloaded from here**: 

https://github.com/greblus/aspeqt/tree/android/%24bootpic

This way all xex files, e.g. just downloaded from the internet will be loaded in high speed using MyPicoDos' fast SIO routines. All you have to do is to boot your Atari from this folder. 

##SIO2BT:

If your Android device has an BT adapter and API level >= 17 (Ice Cream Sandwitch or later) it'll work.

## License (see license.txt file for more details)

Original code up to version 0.6.0 Copyright 2009 by Fatih Aygün. 
Updates since v0.6.0 Copyright 2012 by Ray Ataergin.
Android port of aspeqt-1.0.0.Preview_6 by Wiktor Grebla.

You can freely copy, use, modify and distribute it under the GPL 2.0
license. Please see license.txt for details.

Qt libraries: Copyright by The Qt Company. 

usb-serial-for-Android with support for FTDI chips is based on this project: 
https://github.com/mik3y/usb-serial-for-android

Tango Icons:
http://tango.freedesktop.org/Tango_Icon_Library

High speed code used in the EXE loader was written by Matthias Reichl. 
http://www.horus.com/~hias/atari/

Simple Filedialog for Android:
http://www.scorchworks.com/Blog/simple-file-dialog-for-android-applications/

Animated cassette tape by Michael Bozgounov.
https://dribbble.com/shots/147212-Tape-Cassette-Rotating

PCLINK by TheMontezuma.
https://github.com/TheMontezuma/RespeQt

## Contact concerning this Android port:
Wiktor Grebla: greblus@gmail.com   

## Where to get the adapters:
For SIO2PC-USB hardware purchase visit: www.lotharek.pl or:  http://www.atari8warez.com/  
For SIO2BT please refer to [SIO2BT ordering thread on AtariAge](http://atariage.com/forums/topic/241984-sio2bt-ordering-thread/) or build your own.

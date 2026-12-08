English | [中文](README.zh.md)

# Motion Test

> Merged into [System Check](https://github.com/xiongnemo/ios-system-check) (its Motion tab), where it is updated
> now. This repository is no longer updated; its release stays for those who use it.

A small app for iOS's motion sensors: live values of the accelerometer, gyroscope, attitude (roll / pitch / yaw),
gravity, user acceleration and magnetic heading, under a 3D phone that turns with the phone's attitude. Tap the model
and it faces you again, from the attitude it has now. Written to test the sensors of
[hakios-alioth](https://github.com/xiongnemo/hakios-alioth) -- iOS 16.5 on the Redmi K40 / POCO F3 / Xiaomi Mi 11X.
It has been tried on that port only.

Bundle ID `com.anzupop.ios.motiontest`, version 1.2; iOS 15.0 or later. UIKit, Core Motion and Core Animation only
(the 3D model is `CATransformLayer`s, no Metal).

## Install

Download `MotionTest-1.2.ipa` from [Releases](https://github.com/xiongnemo/ios-motion-test/releases). It is not
signed by Apple. The kit's `assemble` already puts it into the package's `apps` folder, which is installed on the port
at every boot; on the phone the **IPA Installer** app installs an IPA from its download link too. For a new install,
[System Check](https://github.com/xiongnemo/ios-system-check) has this and more. It has not been tried on an iPhone or
iPad.

## Build

```sh
./build.sh                                                   # macOS with Xcode (what GitHub Actions runs)
CC=xnu-clang SDK=$THEOS/sdks/iPhoneOS16.5.sdk ./build.sh     # a clang that targets iOS and links with ld64, an iPhoneOS SDK
```

The IPA is `build/MotionTest.ipa`. GitHub Actions builds it on macOS on every push (the run's artifact); a tag
`v<version>` publishes it on Releases.

## Licence

MIT (`LICENSE`).

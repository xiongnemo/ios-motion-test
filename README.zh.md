[English](README.md) | 中文

# Motion Test

> 已并入 [System Check](https://github.com/xiongnemo/ios-system-check)（它的 Motion 页），以后在那边更新。
> 这个仓库不再更新；发布版留着，给还在用的人。

一个看 iOS 运动传感器的小应用：加速度计、陀螺仪、姿态（roll / pitch / yaw）、重力、用户加速度、磁航向的实时数值，上面还有
一个 3D 手机模型，跟着手机的姿态转。点一下模型，它就以当前姿态为起点，重新正对着你。为了测
[hakios-alioth](https://github.com/xiongnemo/hakios-alioth)（Redmi K40 / POCO F3 / 小米 Mi 11X 上的 iOS 16.5）的传感器而写。
目前只在这个移植上试过。

包名 `com.anzupop.ios.motiontest`，版本 1.2；最低 iOS 15.0。只用 UIKit、Core Motion、Core Animation（3D 模型用
`CATransformLayer`，不需要 Metal）。

## 安装

从 [Releases](https://github.com/xiongnemo/ios-motion-test/releases) 下载 `MotionTest-1.2.ipa`。它没有苹果签名。kit 的
`assemble` 组装时已经把它放进包里的 `apps` 文件夹，移植每次启动都会装上；在手机上也可以用「IPA 安装」（IPA Installer）App
填下载地址安装。新装的话，[System Check](https://github.com/xiongnemo/ios-system-check) 里有这些，还有更多。没有在 iPhone 或
iPad 上试过。

## 编译

```sh
./build.sh                                                   # macOS，用 Xcode（GitHub Actions 就是这么编的）
CC=xnu-clang SDK=$THEOS/sdks/iPhoneOS16.5.sdk ./build.sh     # 一个面向 iOS、用 ld64 链接的 clang，加一份 iPhoneOS SDK
```

产物是 `build/MotionTest.ipa`。每次推送 GitHub Actions 都在 macOS 上编一次（作为那次运行的产物保存）；打 `v<版本>` 标签时
发布到 Releases。

## 许可

MIT（`LICENSE`）。

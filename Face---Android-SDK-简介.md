## 1. Megvii-Facepp Android SDK 项目简介

* 本项目对 [Face++](https://www.faceplusplus.com.cn/) 人脸 SDK 进行了封装，是一套基于armv7、arm64处理器设备的应用程序接口；
* 项目提供了 project 源码，方便集成开发 Face++ 人脸 SDK，也便于开发者在此基础上做出修改；
* Face++ 人脸 SDK 为 C 接口的 SDK，封装后的 SDK 为 Java(Android) 接口，方便 Android 开发者集成和使用。

## 2. 适用对象

* 本项目提供的 SDK 接口需要使用者有一定的 Android 编程基础，并且对 Android NDK 有所了解；
* 项目本身是一个 Android Studio 工程，可以导出 aar 包，也可以导出 jar + *.so 包提供 Eclipse 用户使用；
* 开发者也可以在本 Git Repo 的 release 版本中找到已经编译好的 [联网授权版本](https://github.com/FacePlusPlus/MegviiFacepp-Android-SDK/wiki/%E8%81%94%E7%BD%91%E6%8E%88%E6%9D%83%E4%B8%8E%E9%9D%9E%E8%81%94%E7%BD%91%E6%8E%88%E6%9D%83) SDK 的 aar 或 jar 包；请注意，必须在官网注册账号并购买授权后，才能使用联网授权版本 SDK；
* 如果在 SDK 的开发和使用中遇到问题，欢迎加入 Face++ 讨论群与诸多高手一同探讨（QQ群:152169097）。

## 3. SDK 兼容性

* 本 SDK 适用于 Android 4.0(API 14) 及以上版本；
* 推荐在 Snapdragon 600 或更好 CPU 的 Android 手机上运行，以获得最佳体验。

## 4. [联网授权版本](https://github.com/FacePlusPlus/MegviiFacepp-Android-SDK/wiki/%E8%81%94%E7%BD%91%E6%8E%88%E6%9D%83%E4%B8%8E%E9%9D%9E%E8%81%94%E7%BD%91%E6%8E%88%E6%9D%83) 及 [离线授权版本](https://github.com/FacePlusPlus/MegviiFacepp-Android-SDK/wiki/%E8%81%94%E7%BD%91%E6%8E%88%E6%9D%83%E4%B8%8E%E9%9D%9E%E8%81%94%E7%BD%91%E6%8E%88%E6%9D%83) SDK

* 联网授权版本可以自助在 Face++ 官网注册后下载试用、购买授权。
* 如需获取离线授权版本，可以联系 Face++ 官方客服（商务合作:business-mc@megvii.com）咨询详情。

## 5. 开始使用 SDK

* 您可以选择 [开始使用](https://github.com/FacePlusPlus/MegviiFacepp-Android-SDK/wiki/%E5%BC%80%E5%A7%8B%E4%BD%BF%E7%94%A8) 来学习如何使用源代码编译出一个 aar 或者 jar + *.so 的 Android 库；
* 在完成静态库的编译后，您可以选择 [运行一个 Demo](https://github.com/FacePlusPlus/MegviiFacepp-Android-SDK/wiki/%E8%BF%90%E8%A1%8C%E4%B8%80%E4%B8%AA-Demo) 进一步的学习 Face++ 人脸 SDK 的运行和使用。

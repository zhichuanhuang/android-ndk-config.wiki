mac Android NDK 配置# 
1、下载ndk，解压，下载地址：https://developer.android.com/ndk/downloads/
ndk版本跟电脑系统版本是有关联的，我的mac系统是ios 10.12，所以只能用ndk-14；

2、配置ndk，我的配置如下：
export PATH=$PATH:/Users/huangzhichuan/Library/android-ndk-r14b/
ANDROID_NDK_ROOT=/Users/huangzhichuan/Library/android-ndk-r14b/
export ANDROID_NDK_ROOT

3、就可以直接ndk-build了；

4、如果你的Android.mk Application.mk 和c文件都在jni目录下，那么直接ndk-build是可以的。
如果不在jni目录下，就会出问题了：
Android NDK: Please define the NDK_PROJECT_PATH variable to point to it.    
/Users/huangzhichuan/Library/android-ndk-r14b/build/core/build-local.mk:151: *** Android NDK: Aborting    .  Stop.

高人支招如下：
You need to specify 3 things.
NDK_PROJECT_PATH - the location of your project
NDK_APPLICATION_MK - the path of the Application.mk file
APP_BUILD_SCRIPT - the path to the Android.mk file

These are needed to override the default values of the build script, which expects things to be in the jni folder.

When calling ndk-build use
ndk-build NDK_PROJECT_PATH=/path/to/proj NDK_APPLICATION_MK=/path/to/Application.mk

In Application.mk add
APP_BUILD_SCRIPT := /path/to/Android.mk

首先第一步，在Application中加入Android.mk路径 
比如这两个文件是同级的:
APP_BUILD_SCRIPT := Android.mk

第二步，直接编译：
ndk-build NDK_PROJECT_PATH=. NDK_APPLICATION_MK=Application.mk

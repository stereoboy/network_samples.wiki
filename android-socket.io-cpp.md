
```
git submodule update --init --recursive
```
## Android Build Setup
* References
  * Android Gradle Plugin 4.2.0 (March 2021)
    * https://developer.android.com/build/releases/past-releases/agp-4-2-0-release-notes
  * MVN Repository Version History
    * https://mvnrepository.com/artifact/com.android.tools.build/gradle

| Android Studio | AGP    | Gradle | NDK          | SDK Build Tools | JDK                   | Descriptions |
| ---            | ---    | ---    | ---          | ---             | ---                   | ---          |
| 4.2.2          | 4.2.2  | 6.7.1  | 21.4.7075529 | 30.0.2          | java-11-openjdk-amd64 |              |

| compileSdkVersion | buildToolsVersion | minSdkVersion | targetSdkVersion |
| ---               | ---               | ---           | ---              |
| 33                | 30.0.2            | 29            | 33               |




```diff
diff --git a/socketio/android/local.properties b/socketio/android/local.properties
index d35c1cb..140430a 100644
--- a/socketio/android/local.properties
+++ b/socketio/android/local.properties
@@ -7,5 +7,5 @@
 # Location of the SDK. This is only used by Gradle.
 # For customization when using a Version Control System, please read the
 # header note.
-sdk.dir=
-android.ndkVersion=
\ No newline at end of file
+sdk.dir=/home/rofox/Android/Sdk
+android.ndkVersion=21.4.7075529

```
## Android ABI
* https://developer.android.com/ndk/guides/abis

## SSL for Android

* OpenSSL for Android
  * https://github.com/openssl/openssl/blob/OpenSSL_1_1_1-stable/NOTES.ANDROID
* Android Studio Setup
  * https://developer.android.com/studio/projects/gradle-external-native-builds#groovy


* https://hankyo-dev.tistory.com/entry/Android-%EB%AF%B8%EB%A6%AC-%EB%B9%8C%EB%93%9C%EB%90%9C-Dynamic-Libraryso-file-Android-Project%EC%97%90-%EC%B6%94%EA%B0%80%ED%95%98%EB%8A%94-%EB%B0%A9%EB%B2%95
* https://developer.android.com/studio/projects/gradle-external-native-builds#groovy
```
mkdir app/src/main/jniLibs/
cd app/src/main/jniLibs/
git clone git@github.com:openssl/openssl.git openssl_src

git checkout OpenSSL_1_1_1-stable 
Branch 'OpenSSL_1_1_1-stable' set up to track remote branch 'OpenSSL_1_1_1-stable' from 'origin'.
Switched to a new branch 'OpenSSL_1_1_1-stable'

```

```
export ANDROID_NDK_HOME=/home/rofox/Android/Sdk/ndk/21.4.7075529/
export PATH=$ANDROID_NDK_HOME/toolchains/llvm/prebuilt/linux-x86_64/bin:$ANDROID_NDK_HOME/toolchains/arm-linux-androideabi-4.9/prebuilt/linux-x86_64/bin:$PATH
```
* `x86`
```
pwd
app/src/main/jniLibs
```
```
mkdir x86
cd x86
../openssl_src/Configure --openssldir=../openssl_src  android-x86 -D__ANDROID_API__=30
Configuring OpenSSL version 1.1.1x-dev (0x10101180L) for android-x86
Using os-specific seed configuration
Creating configdata.pm
Creating Makefile

**********************************************************************
***                                                                ***
***   OpenSSL has been successfully configured                     ***
***                                                                ***
***   If you encounter a problem while building, please open an    ***
***   issue on GitHub <https://github.com/openssl/openssl/issues>  ***
***   and include the output from the following command:           ***
***                                                                ***
***       perl configdata.pm --dump                                ***
***                                                                ***
***   (If you are new to OpenSSL, you might want to consult the    ***
***   'Troubleshooting' section in the INSTALL file first)         ***
***                                                                ***
**********************************************************************
```
* `x86_64`
```
mkdir x86_64 && cd x86_64
../openssl_src/Configure --openssldir=../openssl_src  android-x86_64 -D__ANDROID_API__=30
Configuring OpenSSL version 1.1.1x-dev (0x10101180L) for android-x86_64
Using os-specific seed configuration
Creating configdata.pm
Creating Makefile

**********************************************************************
***                                                                ***
***   OpenSSL has been successfully configured                     ***
***                                                                ***
***   If you encounter a problem while building, please open an    ***
***   issue on GitHub <https://github.com/openssl/openssl/issues>  ***
***   and include the output from the following command:           ***
***                                                                ***
***       perl configdata.pm --dump                                ***
***                                                                ***
***   (If you are new to OpenSSL, you might want to consult the    ***
***   'Troubleshooting' section in the INSTALL file first)         ***
***                                                                ***
**********************************************************************
```
* `arm64-v8a`
```
cd app/src/main/jniLibs/arm64-v8a
../openssl_src/Configure --openssldir=../openssl_src  android-arm64 -D__ANDROID_API__=30
Configuring OpenSSL version 1.1.1x-dev (0x10101180L) for android-arm64
Using os-specific seed configuration
Creating configdata.pm
Creating Makefile

**********************************************************************
***                                                                ***
***   OpenSSL has been successfully configured                     ***
***                                                                ***
***   If you encounter a problem while building, please open an    ***
***   issue on GitHub <https://github.com/openssl/openssl/issues>  ***
***   and include the output from the following command:           ***
***                                                                ***
***       perl configdata.pm --dump                                ***
***                                                                ***
***   (If you are new to OpenSSL, you might want to consult the    ***
***   'Troubleshooting' section in the INSTALL file first)         ***
***                                                                ***
```
* `armeabi-v7a`
```
mkdir armeabi-v7a && cd armeabi-v7a
../openssl_src/Configure --openssldir=../openssl_src  android-arm -D__ANDROID_API__=30
Configuring OpenSSL version 1.1.1x-dev (0x10101180L) for android-arm
Using os-specific seed configuration
Creating configdata.pm
Creating Makefile

**********************************************************************
***                                                                ***
***   OpenSSL has been successfully configured                     ***
***                                                                ***
***   If you encounter a problem while building, please open an    ***
***   issue on GitHub <https://github.com/openssl/openssl/issues>  ***
***   and include the output from the following command:           ***
***                                                                ***
***       perl configdata.pm --dump                                ***
***                                                                ***
***   (If you are new to OpenSSL, you might want to consult the    ***
***   'Troubleshooting' section in the INSTALL file first)         ***
***                                                                ***
**********************************************************************
```
* modify all Makefile
```
diff --color ./Makefile Makefile.backup 
22c22
< SHLIB_EXT=.so.$(SHLIB_VERSION_NUMBER)
---
> SHLIB_EXT=.so
```
```
make clean && make -j
```
```
app/src/main/jniLibs (master)$ tree
..
├── arm64-v8a
│   ├── libcrypto.so
│   └── libssl.so
├── armeabi-v7a
│   ├── libcrypto.so
│   └── libssl.so
├── x86
│   ├── libcrypto.so
│   └── libssl.so
└── x86_64
    ├── libcrypto.so
    └── libssl.so
```


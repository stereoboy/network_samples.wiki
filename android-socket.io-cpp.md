```

git submodule update --init --recursive
```
## SSL for Android
```
git clone git@github.com:openssl/openssl.git

git checkout OpenSSL_1_1_1-stable 
Branch 'OpenSSL_1_1_1-stable' set up to track remote branch 'OpenSSL_1_1_1-stable' from 'origin'.
Switched to a new branch 'OpenSSL_1_1_1-stable'

```

```
export ANDROID_NDK_HOME=/home/rofox/Android/Sdk/ndk/21.4.7075529/
export PATH=$ANDROID_NDK_HOME/toolchains/llvm/prebuilt/linux-x86_64/bin:$ANDROID_NDK_HOME/toolchains/arm-linux-androideabi-4.9/prebuilt/linux-x86_64/bin:$PATH

./Configure android-arm64 -D__ANDROID_API__=30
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
**********************************************************************
```
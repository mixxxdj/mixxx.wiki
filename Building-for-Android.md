# Building Mixxx for Android

This guide explains how to build Mixxx for Android using cross-compilation from **Ubuntu 24.04**, as done by the GitHub CI. If you want to build Mixxx for Android from other operating systems, consider using [the unofficial devcontainer definition](https://github.com/acolombier/mixxx/pull/17), which was used to implement this port.

## Prerequisites

Open a terminal and run the following command to source the dependencies script:
```sh
source ./tools/android_buildenv.sh setup
```

## Generate a Signing Key

Unless you have a custom Android build that allows unsigned packages, you need to generate a valid signing key. You can use `keytool` (available in the devcontainer referenced above) to create one.

Run the following command to generate a signing key:
```sh
keytool \
  -genkey \
  -keystore mixxx.keystore \
  -alias mixxx \
  -keyalg RSA \
  -keysize 2048 \
  -validity 365 \
  -keypass mylocalpassword \
  -storepass mylocalpassword \
  -dname "CN=$USER"
```

> [!NOTE] 
> - You can replace `mylocalpassword` with a secure password of your choice.
> - If you change any values (e.g., alias, password, or keystore name), make sure to update the environment variables accordingly later.

## Set Environment Variables

Before preparing the build directory, set the following environment variables to enable signing. Adjust the values if you changed them in the previous step:
```sh
export QT_ANDROID_KEYSTORE_ALIAS=mixxx
export QT_ANDROID_KEYSTORE_KEY_PASS=mylocalpassword
export QT_ANDROID_KEYSTORE_PATH=`pwd`/mixxx.keystore
export QT_ANDROID_KEYSTORE_STORE_PASS=mylocalpassword
```

## Prepare the Build Directory

Assuming your VCPKG folder is named `mixxx-deps-2.7-arm64-android-c13e699`, run the following commands to prepare the build directory:
```sh
mkdir build-android
cd build-android
cmake \
  -DCMAKE_TOOLCHAIN_FILE=`pwd`/../buildenv/mixxx-deps-2.7-arm64-android-c13e699/scripts/buildsystems/vcpkg.cmake \
  -DCMAKE_SYSTEM_NAME=Android \
  ..
```

> [!NOTE] 
> If you are using a different VCPKG folder, update the path in the command above.

## Start the Build
Run the following command to start the build process:
```sh
cmake --build . --target apk
```

> [!NOTE] 
> You must explicitly specify the `apk` target, as some targets (e.g., `mixxx-test`) are currently broken due to library conflicts (e.g., OpenMP).

## Locate the APK

Once the build is successful, the APK file will be located at:
```
./android-build/build/outputs/apk/release/android-build-release-signed.apk
```

## Install and Run the APK

Qt provides a Python script to easily install and run the APK on a phone connected via ADB. Assuming your VCPKG folder is named `mixxx-deps-2.7-arm64-android-c13e699`, run the following command:

```sh
../buildenv/mixxx-deps-2.7-arm64-android-c13e699/installed/x64-linux-release/tools/Qt6/bin/qt-android-runner.py \
  --adb "$(which adb)" \
  --build-path "./android-build" \
  --apk "./android-build/build/outputs/apk/release/android-build-release-signed.apk" \
  --install
```

> [!NOTE] 
> If you are using a different VCPKG folder, update the path in the command above.

---

## Troubleshooting
- If you encounter issues with the build, ensure all dependencies are correctly installed.
- If you change the signing key, you must uninstall the previous APK before installing the new one.
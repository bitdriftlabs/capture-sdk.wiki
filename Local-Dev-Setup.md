## Pre-requisites

See the [dependencies section of our main runbook](https://github.com/bitdriftlabs/capture-sdk/wiki/Building-Requirements) for instructions on installing the pre-requisites.

## iOS

#### Xcode

Xcode 26.0.1 is used to compile Capture SDK on macOS. Download it from https://developer.apple.com/download/.

*If you install Xcode directly from the App store you will likely not get
the specific version above. Either install it manually or override the
version in your .bazelrc like this:*

```
build --xcode_version=26.0.1
```

Bazel can also get confused about the status of Xcode installation so if you run into issues with stale version confusion do:

```
./bazelw clean --expunge
./bazelw shutdown
```

If you are using a different version of Xcode/simulator you may also need to adjust the following settings while running the commands (or in `.bazelrc` configuration) to match your environment:

```
./bazelw build --ios_simulator_device="iPhone 15"
./bazelw build --ios_simulator_version=17.5
./bazelw build --xcode_version=16.1
```

### Running the tests

To run the unit tests on the command-line, use:

```
./bazelw test //test/platform/swift/unit_integration/core:test --ios_simulator_device="iPhone 16"
```

where the simulator device is any of the sims installed via Xcode settings > Components

To run the tests in Xcode, select "iOS Capture Unit Integration Tests" from the filter in the middle of the top bar and select Product > Test (Command + U) from the menu.

### Running example app

To create Xcode project iOS Capture SDK:

```bash
./bazelw run :xcodeproj
xed . // opens generated project
```

To build and run the iOS example app:

```bash
# Direct build (fastest for development)
make run-ios-app-direct

# Build via static XCFramework
make run-ios-app-xcframework

# Build via dynamic XCFramework
make run-ios-app-dynamic
```

#### Installing example app in real device
1. Make sure your bitdrift account has been added to Contrast Labs Inc Team (`33XQXT255C`) in https://developer.apple.com (contact Miguel, Martin, or Pete for access).
2. Make sure you can access https://developer.apple.com/account/resources/identifiers/list and that you see an entry called "Wildcard"
3. Go to Xcode and open the `Signing and Capabilities` menu in the Capture project options. Enable `Automatically manage signing` and select `Contrast Labs Inc` from the `Team` dropdown (you might need to add your bitdrift account first). Take note of the `Provisioning Profile` name shown in the (i) tooltip.
<img src="https://github.com/user-attachments/assets/7982c21e-04c7-448a-9ba2-e209a2ad2df6" />

4. Make sure that the Provisioning Profile name matches locally what you have in your [bazel/ios/BUILD](https://github.com/bitdriftlabs/capture-sdk/blob/0338982a96f7b01897f7a32abc9d232e94866e22/bazel/ios/BUILD#L22) file, e.g. `PROFILE_NAME = "iOS Team Provisioning Profile: *"` (you can also change the value to `managed_by_xcode = True` to make it match your XCode settings). 
5. You should be able to now Build and Run the app in your phone (make sure the right app and device are selected, e.g. `iOS Hello World App > MyIphone`).

If you have issues or want to reset state you can try deleting your provisioning profile from `~/Library/Developer/Xcode/UserData/Provisioning\ Profiles` and re-enabling the `Automatically manage signing` checkbox. You can also try deleting any build data from `~/Library/Developer/Xcode/DerivedData/Capture-*`

## Android

Local dev setup has only been tested on MacOS running ARM-compatible models.

### 1. Set up JDK

Azul provides JDK releases that are ARM compatible (do not require Rosetta).

Using Homebrew to setup your machine, you can run the following commands to get the correct Zulu JDKs installed.

```console
brew tap mdogan/zulu
brew install --cask zulu-jdk8 zulu-jdk11 zulu-jdk17
```

To install without Homebrew you can follow these instructions: [https://docs.azul.com/core/zulu-openjdk/install/macos](https://docs.azul.com/core/zulu-openjdk/install/macos)

### 2. Import demo app project into Android Studio

- Install [Android Studio](https://developer.android.com/studio/archive/). The latest verified-to-work version is **Android Studio Quail 2 | 2026.1.2**. When asked to choose between default or custom installation selecting standard works fine.

#### Gradle: Open Capture SDK project in Android Studio

Setup the environment, open Android Studio.

1. Open Android Studio from terminal (e.g. open -a "Android Studio")

Alternatively you can also set your path via `launchctl setenv PATH "your_path_details"` as it persistent from restarts.

2. `Open...` and select folder `/capture-sdk/platform/jvm`. This should automatically kick off the Gradle sync process.

    - If you get an `NDK not installed` error:

        ![](https://github.com/bitdriftlabs/capture-sdk/blob/main/docs/images/android_local_gradle_error.png)

    - Go to Tools > SDK Manager > Android SDK > SDK Tools. Make sure that "Show Package Details" is checked and install the NDK version that is required by the project (currently `27.2.12479018`).

        ![](https://github.com/bitdriftlabs/capture-sdk/blob/main/docs/images/android_local_gradle_ndk.png)

3. Install the Android SDK packages the project compiles against (these must match `tools/android_toolchain_versions.sh`):

    - Tools > SDK Manager > Android SDK > **SDK Platforms**: check "Show Package Details" and install **Android SDK Platform 37.0** (Android 17).
    - Tools > SDK Manager > Android SDK > **SDK Tools**: check "Show Package Details" and install **Android SDK Build-Tools 37.0.0**.
    - Or from the command line:

        ```bash
        ~/Library/Android/sdk/cmdline-tools/latest/bin/sdkmanager "platforms;android-37.0" "build-tools;37.0.0"
        ```

    - If sync fails with `Failed to find Build Tools revision 37.0.0`, install it as above (or click "Install Build Tools 37.0.0 and sync project").
    - The warning `We recommend using a newer Android Gradle plugin to use compile SDK version 37.0` is expected with the current AGP and can be ignored.
    - `sdkmanager` warning `This version only understands SDK XML versions up to 3...` means your command-line tools are older than Android Studio; update **Android SDK Command-line Tools** in SDK Tools to silence it.

4. Run/debug the test app either on an emulated or physical device. To exercise Android 17 behavior (the test app targets API 37), use an Android 17 (API 37) emulator.

#### Bazel

The recommended way of building and running the test app using bazel is via the command line.

#### Useful Bazel Commands

Build the standalone capture AAR library (for arm 64):
`./bazelw build --config=android --android_platforms=@rules_android//:arm64-v8a :capture_aar --config abort-panic`

Build the HelloWorld test app (for arm 64):
`./bazelw build --config=android --android_platforms=@rules_android//:arm64-v8a :android_app --config abort-panic`

You can then iinstall the generated apk into a connected device or emulator with:
`adb install ./bazel-bin/examples/android/android_app.apk`

#### Open Capture SDK project in Android Studio

- Install [bazel plugin](https://plugins.jetbrains.com/plugin/9185-bazel-for-android-studio)

Set up the environment, open Android Studio.

1. Add a new bazel project:

![](https://github.com/bitdriftlabs/capture-sdk/blob/main/docs/images/android_local_dev_import_bazel_project.png)

2. Select your repository root path and hit Next:

![](https://github.com/bitdriftlabs/capture-sdk/blob/main/docs/images/android_local_dev_root_path.png)

3. Import the `.bazelproject` file from the root directory and hit Next:

![](https://github.com/bitdriftlabs/capture-sdk/blob/main/docs/images/android_local_dev_copy_external.png)

4. You will see a screen similar to the one below, hit Finish and the project should auto-sync:

![](https://github.com/bitdriftlabs/capture-sdk/blob/main/docs/images/android_local_dev_finish.png)

5. Run the project.

![](https://github.com/bitdriftlabs/capture-sdk/blob/main/docs/images/android_local_dev_run.png)

#### Run tests
To run only the JVM tests from command line with bazel use:
`./bazelw test //platform/jvm/...`

- If you get an error trying to run tests from Android Studio, you need to install LLVM
`brew install llvm`

and add it to your path, e.g.

`echo 'export PATH="/opt/homebrew/opt/llvm/bin:$PATH"' >> ~/.zshrc`
# Notes for contributors

This plugin was designed as a [federated plugin](https://docs.flutter.dev/packages-and-plugins/developing-packages#federated-plugins) to make it easier to support multiple versions of Unity. Instead of having confusing branching code for different versions of Unity, and cases where fixing a problem with one version of Unity will break another, the idea is to create separate sub-packages which can be maintained and updated separately.

This plugin is organised as follows:

- `flutter_embed_unity`: this is the main app-facing package, which you should depend on in your Flutter app's `pubspec.yaml`
- `flutter_embed_unity_2022_3_android`: the Android platform package for this plugin, supporting Unity 2022.3 LTS
- `flutter_embed_unity_6000_0_android`: the Android platform package for this plugin, supporting Unity 6000.0 LTS. This is a separate package on Android due to breaking changes in Unity.
- `flutter_embed_unity_2022_3_ios`: the iOS platform package for this plugin, supporting Unity 2022.3 LTS and 6000.0 LTS
- `flutter_embed_unity_platform_interface`: The package that glues the app-facing package to the platform package(s). This package declares an interface that any platform package must implement to support the app-facing package. Having a single package that defines this interface ensures that all platform packages implement the same functionality in a uniform way.
- `example_unity_2022_3_project`: a Unity 2022.3 project for building into the example project, for demo and development purposes
- `example_unity_6000_0_project`: a Unity 6000.0 project for building into the example project, for demo and development purposes

For example, if you wanted to support Unity 2019.4 on Android, you would create a separate package called `flutter_embed_unity_2019_4_android` by copying the `flutter_embed_unity_2022_3_android` and making changes as required (it would be best to keep the structure as similar as possible to help maintainability by other contributors).

A separate example Unity project for that version of Unity should also be created at the root of the repository to be used in the example app.

The [pubspec.yaml for the public facing package](https://github.com/jamesncl/flutter_embed_unity/blob/main/flutter_embed_unity/pubspec.yaml) defines which packages are currently the default 'endorsed' package, for example:

```
flutter:
  plugin:
    platforms:
      android:
        default_package: flutter_embed_unity_6000_0_android
      ios:
        default_package: flutter_embed_unity_2022_3_ios
```

The user can choose to use `flutter_embed_unity_2019_4_android` instead by depending on it directly it in their app's pubspec.yaml. Alternatively, for newer LTS versions of Unity, the default endorsed package could be updated as a breaking change.

Note that no changes were needed to the Unity 2022.3 package to support Unity 6 LTS on iOS, so flutter_embed_unity_2022_3_ios can be used for both versions of Unity.


# Running the examples

The best way to get started with development is to run the example first.

There are 3 example projects: one for the app-facing package, which will run on both iOS and Android (`flutter_embed_unity/flutter_embed_unity/example`), one for the Android platform implementation package (`flutter_embed_unity/flutter_embed_unity_2022_3_android/example`) and one for the iOS platform implementation package (`flutter_embed_unity/flutter_embed_unity_2022_3_ios/example`).

If you just want to test the example, use the public facing package example, which you can run on Android or iOS.

If you want to do development on the plugin, you should use the platform implementation examples, because this will allow you to more easily edit the source code in Android Studio / Xcode etc. with code completion, compiler warnings etc.


## Preparing the examples for plugin development

- Checkout the repository
- Using [the README](https://github.com/learntoflutter/flutter_embed_unity/tree/main/flutter_embed_unity#readme) as a guide, export either the example Unity 2022.3 or example Unity 6 project to the example Flutter app's relevant unityLibrary folder (for example, `flutter_embed_unity/flutter_embed_unity_6000_0_android/example/android/unityLibrary` for Unity 6 on Android or `flutter_embed_unity/flutter_embed_unity_2022_3_ios/example/ios/unityLibrary` for iOS)
- `cd` to the example Flutter app directory and `flutter run` to run the example

Depending on your setup, you may also need to do some juggling of Android environment to find the right combination of Gradle, AGP, JDK and Android Studio which work for you. This is out of scope for this wiki but: 

<details><summary>click here to show some (possibly out of date) hints</summary>

**(Android only) Choose a combination of Gradle, AGP, JDK and Android Studio which works for you**

Unity 2022.3 is now relatively old, and the Android library project which is produced by the Unity 'export as a library' function relies on versions of Gradle, AGP and JDK which are gradually becoming obsolete. Therefore the example project may not build with your version of Android Studio out of the box due to some of the following issues:

- Android Studio 2024 / Ladybug now bundles Java 21 as the built-in JDK
- Flutter by default uses the JDK which is bundled with Android Studio.
- Java 21 requires gradle 8.4 or later 
- Later versions of Gradle are more picky about the version of NDK which is used, and Unity 2022.3 by default uses NDK 23.1.7779620 which comes bundled in Unity (see `flutter_embed_unity/example/android/unityLibrary/build.gradle`)
- Different versions of Flutter have different expectations on what versions of Gradle and AGP are used (you may notice warnings when compiling)

The solution to what combination of versions you use will depend on what constraints and dependencies you have in your own development environment. The following are some pieces of advice to help you resolve these problems.


**Changing the version of Gradle and AGP to fit your version of Flutter**

The version of `com.android.application` in `flutter_embed_unity/example/android/settings.gradle` is the version of AGP (Android Gradle Plugin) used by the example project. The version of the `distributionUrl` in `flutter_embed_unity/example/android/gradle/wrapper/gradle-wrapper.properties` is the version of Gradle used. You can amend these as required. Use [the compatibility matrix](https://docs.gradle.org/current/userguide/compatibility.html) to figure out which versions of Gradle and AGP are compatible with each other.

The following are the versions of Gradle and AGP which the `flutter create` command uses in new projects, for different versions of Flutter. These should be considered the recommended versions to use:

**Flutter 3.38.7**
```
distributionUrl=https\://services.gradle.org/distributions/gradle-8.14-all.zip
plugins {
    id("com.android.application") version "8.11.1" apply false
    id("org.jetbrains.kotlin.android") version "2.2.20" apply false
}
```


**Flutter 3.35.7**
```
distributionUrl=https\://services.gradle.org/distributions/gradle-8.12-all.zip
plugins {
    id("com.android.application") version "8.9.1" apply false
    id("org.jetbrains.kotlin.android") version "2.1.0" apply false
}
```


**Flutter 3.32.8**
```
distributionUrl=https\://services.gradle.org/distributions/gradle-8.12-all.zip
plugins {
    id("com.android.application") version "8.7.3" apply false
    id("org.jetbrains.kotlin.android") version "2.1.0" apply false
}
```

**Flutter 3.29.0**
```
distributionUrl=https\://services.gradle.org/distributions/gradle-8.10.2-all.zip
plugins {
    id("com.android.application") version "8.7.0" apply false
    id("org.jetbrains.kotlin.android") version "1.8.22" apply false
}
```

**Flutter 3.24.5 & 3.27.4**
```
distributionUrl=https\://services.gradle.org/distributions/gradle-8.3-all.zip
plugins {
    id "com.android.application" version "8.1.0" apply false
    id "org.jetbrains.kotlin.android" version "1.8.22" apply false
}
```

**Flutter 3.22.3 & 3.19.6**
```
distributionUrl=https\://services.gradle.org/distributions/gradle-7.6.3-all.zip
plugins {
    id "com.android.application" version "7.3.0" apply false
    id "org.jetbrains.kotlin.android" version "1.7.10" apply false
}
```

**Flutter 3.16.9**
```
distributionUrl=https\://services.gradle.org/distributions/gradle-7.5-all.zip
ext.kotlin_version = '1.7.10'
plugins {
    id "com.android.application" version "7.3.0" apply false
}
```

~~Note that if you upgrade the example project to gradle 8 or later, you may encounter a `Namespace not specified` build error. This is because the example project includes an AR library which is still using the old Gradle 7. To resolve this, remove the package name `com.UnityTechnologies.XR.Manifest` from `example/android/unityLibrary/xrmanifest.androidlib/AndroidManifset.xml` and add it to `example/android/unityLibrary/xrmanifest.androidlib/build.gradle`:~~
(this is now added automatically by the Unity exporter scripts)

```
android {
    namespace 'com.UnityTechnologies.XR.Manifest'
    ...
}
```

**Downgrading the version of JDK used by Android Studio**

You can downgrade later versions of Android Studio to use earlier versions of JDK, which support earlier versions of Gradle and may resolve build errors. For example, Android Studio Ladybug by default uses JDK 21, which will not build the example projects because it requires Gradle 8.4. You can change this to use JDK 17 instead, which still supports the versions of Gradle used in the example project.

- download the latest version of OpenJDK 17.x (on a Mac, it's recommended to download to `/Library/Java/JavaVirtualMachines/`, which is where Android Studio will look for external JDKs)
- tell Flutter to use the JDK using `flutter config --jdk-dir` - for example if you have downloaded to `/Library/Java/JavaVirtualMachines/`, use `flutter config --jdk-dir /Library/Java/JavaVirtualMachines/jdk-17.0.2.jdk/Contents/Home`
- set JAVA_HOME to the same location
- open the Android sub-project, go to All Settings -> Build, Execution & Deployment -> Build Tools -> Gradle, change the android Gradle project to use the new Gradle JDK)

</details>


### Changing dependencies to local paths

The examples can now be run. However, any local changes you make to plugin source code will not be picked up by the examples, because they depend on published versions. Therefore if you want to work on the plugin and use the examples to test changes, you need to change the dependencies to local paths.

For example, for the Android 2022.3 example, change `flutter_embed_unity/flutter_embed_unity_2022_3_android/example/pubspec.yaml`:

```
dependencies:
  ...
  flutter_embed_unity_2022_3_android: 
    path: ../
  flutter_embed_unity:
    path: ../../flutter_embed_unity
```

Or for iOS, change `flutter_embed_unity/flutter_embed_unity_2022_3_ios/example/pubspec.yaml`:

```
dependencies:
  ...
  flutter_embed_unity_2022_3_ios: 
    path: ../
  flutter_embed_unity:
    path: ../../flutter_embed_unity
```

And also change `flutter_embed_unity/flutter_embed_unity/pubspec.yaml`:

```
dependencies:
  ...
  flutter_embed_unity_2022_3_android: 
    path: ../flutter_embed_unity_2022_3_android
  flutter_embed_unity_2022_3_ios:
    path: ../flutter_embed_unity_2022_3_ios
```

# Develop the plugin

Now you should be able to develop the plugin platform source code, and use the platform example projects to test your changes. 

Follow [the Flutter documentation on opening plugin code in Android Studio or Xcode](https://docs.flutter.dev/packages-and-plugins/developing-packages#step-2b-add-android-platform-code-kt-java) to get syntax highlighting etc. to work properly. If you're using Flutter Swift Package Manager integration for iOS, open the `example/ios/Runner.xcworkspace` and use the linked swift package under Runner -> Flutter -> flutter_embed_unity_2022_3_ios:

<img width="338" height="479" alt="Screenshot 2026-04-13 at 17 04 27" src="https://github.com/user-attachments/assets/822c8813-749d-4a18-9a6f-e127eef21126" />



# Developer notes

## Unity classes .jar

The Android package contains a JAR file in `flutter_embed_unity\flutter_embed_unity_2022_3_android\android\libs` containing bits of Unity code for Android such as the `UnityPlayer` which basically runs Unity. This was copied from the Unity editor install folder, for example at `Unity Editors\2022.3.7f1\Editor\Data\PlaybackEngines\AndroidPlayer\Variations\il2cpp\Release\Classes`, and renamed to make it clear which version of Unity it is from. 

It is included in the Android plugin project via a dependency in `flutter_embed_unity\flutter_embed_unity_2022_3_android\android\build.gradle`:

```
compileOnly fileTree(dir: 'libs', include: ['*.jar'])
```

> To develop for a different version of Unity, make sure to replace this file!


## UnityFramework.framework stubs

To get the plugin to compile and allow Xcode syntax highlighting etc. while developing, a stub of UnityFramework.framework is used. You can find this in `flutter_embed_unity_2022_3_ios/ios/flutter_embed_unity_2022_3_ios/UnityFrameworkStubs`. The stub just contains the headers required to get `import UnityFramework` to be found by Xcode with the required function definitions, with no implementation. When the final app is compiled, the stub is replaced by the embedded UnityFramework.framework from the exported Unity project.

Here's how these were created:


### Creating the stub static libraries (.a)

1. Create an empty source file:

```bash
echo "" > empty.c
``` 

2. Compile this empty source for Arm64 device and archive into `libUnityFramework_device.a` (so it's a valid archive file, but it's basically empty, no implementation)

```bash
clang -x c empty.c -target arm64-apple-ios12.0 -c -o stub_arm64.o
ar rcs libUnityFramework_device.a stub_arm64.o
```

3. Compile for arm64 and x86_64 simulator and merge both simulator object files into one fat archive `libUnityFramework_simulator.a`:

```bash
clang -x c empty.c -target arm64-apple-ios12.0-simulator -c -o stub_sim_arm64.o
clang -x c empty.c -target x86_64-apple-ios12.0-simulator -c -o stub_sim_x86_64.o
lipo -create stub_sim_arm64.o stub_sim_x86_64.o -output libUnityFramework_simulator.a
```

You should now have `libUnityFramework_device.a` and `libUnityFramework_simulator.a`

### Assembling into framework stubs

To create the framework stub, you need the `.a` files from above and some `.h` headers, which you can copy from the Unity editor (e.g. `/Applications/Unity/Hub/Editor/6000.3.11f1/PlaybackEngines/iOSSupport/Trampoline/UnityFramework`)

Due to differences in how Cocoapods and Swift Package Manager (SPM) manage dependencies, there are two versions of the stub:

#### StaticLibrary for SPM

An XCFramework with the following folder structure (just showing the ios-arm64 slice for brevity):

```
UnityFramework.xcframework/
  ios-arm64/ 
    Headers/
      UnityFramework.h     <-- The main header copied from unity
    Modules/
      module.modulemap
    libUnityFramework.a    <-- The static library (the device version)
  ios-arm64_x86_64-simulator/
    ...  <-- Same for the simulator (use the simulator .a)
```

This layout is a pure static library with headers and a modulemap provided separately.
SPM fully understands this format and does not embed the library into the final app, which avoids conflicts with the real UnityFramework.framework embedded in the user's app.

Unfortunately it seems that CocoaPods just doesn't understand this format, or does not treat it as a Swift module, so `import UnityFramework` doesn't work. What does seem to work is wrapping it in a framework bundle:

#### StaticFramework for CocoaPods

Reorganised the framework into the following folder structure, one for arm-64 and one for sim (I'm just showing the arm-64 one below). Also had to add UnityAppController.h to get it to build (UnityAppController.h was also stripped down to the bare minimum code to avoid having to import more headers), and renamed the libUnityFramework.a to UnityFramework (whatever file is named the same as the framework is the "binary", which can actually just be a static .a)

```
temp/arm64/UnityFramework.framework/
  UnityFramework   <-- this is the libUnityFramework.a file, just renamed
  Info.plist  <-- see below
  Headers/
    UnityFramework.h
    UnityAppController.h  < -- added this

temp/sim/UnityFramework.framework/
  ...
```

Added this Info.plist:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>CFBundleExecutable</key>
    <string>UnityFramework</string>
    <key>CFBundleIdentifier</key>
    <string>com.learntoflutter.UnityFramework</string>
    <key>CFBundleName</key>
    <string>UnityFramework</string>
    <key>CFBundlePackageType</key>
    <string>FMWK</string>
    <key>CFBundleShortVersionString</key>
    <string>1.0</string>
    <key>CFBundleVersion</key>
    <string>1</string>
</dict>
</plist>
```

Then ran:

```
xcodebuild -create-xcframework \
  -framework temp/arm64/UnityFramework.framework \
  -framework temp/sim/UnityFramework.framework \
  -output UnityFramework.xcframework
```

This produces a version of the stub which wraps the same static library inside a .framework bundle. CP recognizes framework bundles as proper modules, so import UnityFramework now works correctly when building with CP. The final structure is (just showing arm64 slice):

```
UnityFramework.xcframework/
  ios-arm64/
    UnityFramework.framework/
      UnityFramework
      Info.plist
      Headers/
        UnityFramework.h
        UnityAppController.h
      Modules/
        module.modulemap
  ios-arm64_x86_64-simulator/
    ...
  Info.plist   <-- generated by xcodebuild
```


> [!IMPORTANT]
> To develop for a different version of Unity, you may need to update the headers in the stub!


## `-Wl,-U,_FlutterEmbedUnityIos_sendToFlutter`

This is a slight hack borrowed from https://pub.dev/packages/flutter_unity which allows us to easily send messages from Unity to Flutter without having to mess around with manually editing Unity files.

> `-Wl` allows us to pass additional options to the linker (`ld`) when it is invoked
> `-U` tells the linker to force the symbol `_FlutterEmbedUnityIos_sendToFlutter` to be entered in the output file as an undefined symbol. It will be linked instead to a C function defined in `flutter_embed_unity_2022_3_ios/ios/Classes/SendToFlutter.swift`

See [the linker documentation](https://linux.die.net/man/1/ld) for more 


# Resources

The following may be useful for plugin developers

- [Unity manual: Structure of a Unity Xcode Project](https://docs.unity3d.com/Manual/StructureOfXcodeProject.html)
- [Unity manual: Structure of an Android project](https://docs.unity3d.com/Manual/android-gradle-overview.html)
- [https://docs.unity3d.com/2022.3/Documentation/Manual/UnityasaLibrary.html](https://docs.unity3d.com/2022.3/Documentation/Manual/UnityasaLibrary.html)
- [Official documentation of integrating Unity into an app](https://github.com/Unity-Technologies/uaal-example/blob/master/docs/android.md)
- Old and very out of date but still useful background: [https://forum.unity.com/threads/using-unity-as-a-library-in-native-ios-android-apps.685195/](https://forum.unity.com/threads/using-unity-as-a-library-in-native-ios-android-apps.685195/)
- `UnityPlayerActivity.java` source can be found in the unity install folder, for example: `<Unity hub editors install folder>\2022.3.7f1\Editor\Data\PlaybackEngines\AndroidPlayer\Source\com\unity3d\player\UnityPlayerActivity.java`

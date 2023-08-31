There are 3 example projects: one for the public facing package, which will run on both iOS and Android (`flutter_embed_unity/flutter_embed_unity/example`), one for the Android platform implementation package (`flutter_embed_unity/flutter_embed_unity_2022_3_android/example`) and one for the iOS platform implementation package (`flutter_embed_unity/flutter_embed_unity_2022_3_ios/example`)

If you just want to test the example, use the public facing package example.

If you want to do development on the plugin, you should use the platform implementation examples, because this will allow you to more easily edit the source code in Android Studio / xcode etc. with code completion, compiler warnings etc.

## Running platform implementation examples

- Checkout the repository
- Create a folder called `unityLibrary` at:
  - `flutter_embed_unity/flutter_embed_unity_2022_3_android/example/android/unityLibrary` for Android or
  - `flutter_embed_unity/flutter_embed_unity_2022_3_ios/example/ios/unityLibrary` for iOS
- Install Unity 2022.3 LTS
- Open [the example Unity project](https://github.com/jamesncl/flutter_embed_unity/tree/main/example_unity_2022_3_project)
- In Unity, go to `Flutter Embed -> Export project to Flutter app` (iOS or Android), and choose the export folder you created earlier
- Open the example Flutter project:
  - `flutter_embed_unity/flutter_embed_unity_2022_3_android/example` for Android or
  - `flutter_embed_unity/flutter_embed_unity_2022_3_ios/example` for iOS
- Run the project (on a real device!)
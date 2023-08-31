# Developing for other LTS versions of Unity

Because this is a [federated plugin](https://docs.flutter.dev/packages-and-plugins/developing-packages), supporting other versions of Unity can be achieved by developing a separate package. This will prevent having to have confusing branching logic in native code to handle different behaviours of different versions of Unity, allow them to be maintained and updated separately and giving the user more control and stability. The [pubspec.yaml for the public facing package](https://github.com/jamesncl/flutter_embed_unity/blob/main/flutter_embed_unity/pubspec.yaml) defines which packages are currently the default 'endorsed' package, for example:

```
flutter:
  plugin:
    platforms:
      android:
        default_package: flutter_embed_unity_2022_3_android
      ios:
        default_package: flutter_embed_unity_2022_3_ios
```

If a different package was developed, for example `flutter_embed_unity_2021_3_android`, the user can choose to use that package instead by depending on it directly it in their app's pubspec.yaml.

Only LTS versions of Unity should be supported, to maximise stability: otherwise, changes to undocumented features can more easily break the plugin.

To develop a new package, an existing one should be copied as a template so that the native code structure remains as similar as possible and easier to maintain.

An example Unity project should also be created at the root of the repository to be used in the example flutter app.


# Resources

The following may be useful for plugin developers

- [https://docs.unity3d.com/2022.3/Documentation/Manual/UnityasaLibrary.html](https://docs.unity3d.com/2022.3/Documentation/Manual/UnityasaLibrary.html)
- [Official documentation of integrating Unity into an app](https://github.com/Unity-Technologies/uaal-example/blob/master/docs/android.md)
- Old and very out of date but still useful background: [https://forum.unity.com/threads/using-unity-as-a-library-in-native-ios-android-apps.685195/](https://forum.unity.com/threads/using-unity-as-a-library-in-native-ios-android-apps.685195/)
- `UnityPlayerActivity.java` source can be found in the unity install folder, for example: `<Unity hub editors install folder>\2022.3.7f1\Editor\Data\PlaybackEngines\AndroidPlayer\Source\com\unity3d\player\UnityPlayerActivity.java`

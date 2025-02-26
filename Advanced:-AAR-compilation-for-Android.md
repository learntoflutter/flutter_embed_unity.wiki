This has not been tested and requires some advanced knowledge so is currently out of scope for raising issues, but the rough 

    Export Android from Unity as a project.
    Modify the Unity build.gradle to make it a plugin.
    apply plugin: ‘com.android.library'
    Modify the Unity androidmanifest to remove some intent/activity stuff.
    Build the modified project into an AAR using Android Studio.
    Import the AAR in Flutter gradle files.

Pro:

    Simplifies the Flutter build. No Unity build errors during a Flutter build.
    should avoid most Unity <-> Flutter version conflicts.
    AAR is more portable between computers than a Unity project with build commands.

Cons:

    Adds an extra Android build step
    Maybe Unity profiling/debugging issues?
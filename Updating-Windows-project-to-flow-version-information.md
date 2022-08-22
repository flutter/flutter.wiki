This guide will be available here after the next Flutter stable release: https://docs.flutter.dev/development/platform-integration/windows/version-migration

<details>
<summary>Previous content...</summary>

> **Warning**
> This guide is for a future release of Flutter. Please ignore it for now!

_If you `flutter create`d your project prior to Flutter **TODO**, this may apply to your project_

# Background
Flutter **TODO** added support for setting your Windows app's version from
the `pubspec.yaml` file or through the `--build-name` and `--build-number` build arguments.

Projects created before Flutter version **TODO** will need to be migrated to support versioning.

# Migration steps

Your project can be updated manually using these steps:

1. Verify you are on Flutter version **TODO** or newer using `flutter --version`
2. If needed, use `flutter upgrade` to update to the latest version of the Flutter SDK
3. Backup your project, possibly using git or some other version control system
4. Delete the `windows/runner/CMakeLists.txt` and `windows/runner/Runner.rc` files
5. Run `flutter create --platforms=windows .`
6. Review the changes to your `windows/runner/CMakeLists.txt` and `windows/runner/Runner.rc` files

We are also working on a [`flutter migrate` command](http://flutter.dev/go/flutter-migrate) to help you through these steps.

# Example

Here's an example of updating a project: https://github.com/flutter/gallery/pull/721/files

1. Changes to `windows/runner/CMakeLists.txt`:

```diff
 # Apply the standard set of build settings. This can be removed for applications
 # that need different build settings.
 apply_standard_settings(${BINARY_NAME})
 
+# Add preprocessor definitions for the build version.
+target_compile_definitions(${BINARY_NAME} PRIVATE "FLUTTER_VERSION=\"${FLUTTER_VERSION}\"")
+target_compile_definitions(${BINARY_NAME} PRIVATE "FLUTTER_VERSION_MAJOR=${FLUTTER_VERSION_MAJOR}")
+target_compile_definitions(${BINARY_NAME} PRIVATE "FLUTTER_VERSION_MINOR=${FLUTTER_VERSION_MINOR}")
+target_compile_definitions(${BINARY_NAME} PRIVATE "FLUTTER_VERSION_PATCH=${FLUTTER_VERSION_PATCH}")
+target_compile_definitions(${BINARY_NAME} PRIVATE "FLUTTER_VERSION_BUILD=${FLUTTER_VERSION_BUILD}")
+
 # Disable Windows macros that collide with C++ standard library functions.
 target_compile_definitions(${BINARY_NAME} PRIVATE "NOMINMAX")
```

Changes to `windows/runner/Runner.rc`:

```diff
 // Version
 //
 
-#ifdef FLUTTER_BUILD_NUMBER
-#define VERSION_AS_NUMBER FLUTTER_BUILD_NUMBER
+#if defined(FLUTTER_VERSION_MAJOR) && defined(FLUTTER_VERSION_MINOR) && defined(FLUTTER_VERSION_PATCH) && defined(FLUTTER_VERSION_BUILD)
+#define VERSION_AS_NUMBER FLUTTER_VERSION_MAJOR,FLUTTER_VERSION_MINOR,FLUTTER_VERSION_PATCH,FLUTTER_VERSION_BUILD
 #else
-#define VERSION_AS_NUMBER 1,0,0
+#define VERSION_AS_NUMBER 1,0,0,0
 #endif
 
-#ifdef FLUTTER_BUILD_NAME
-#define VERSION_AS_STRING #FLUTTER_BUILD_NAME
+#if defined(FLUTTER_VERSION)
+#define VERSION_AS_STRING FLUTTER_VERSION
 #else
 #define VERSION_AS_STRING "1.0.0"
 #endif
 ```
</details>
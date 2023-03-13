# Impeller

## Overview

Impeller is a new rendering runtime for Flutter. It is our solution to Flutter's [early-onset jank](https://github.com/flutter/flutter/projects/188) issue. Impeller precompiles a [smaller, simpler set of shaders](https://github.com/flutter/flutter/issues/77412) at Engine build time so that they will not be compiled while an app is running.

Overall, Impeller has the following objectives:

* **Predictable Performance**: All shader compilation and reflection is performed offline at build time. All pipeline state objects are built upfront. Caching is explicit and under the control of the engine.
* **Instrumentable**: All graphics resources (textures, buffers, pipeline state objects, etc..) are tagged and labeled. Animations can be captured and persisted to disk without affecting per-frame rendering performance.
* **Portable**: Not tied to a specific client rendering API. Shaders are authored once and converted to backend specific formats as necessary.
* **Uses Modern Graphics APIs Effectively**: Makes heavy use of (but doesn’t depend on) features available in Modern APIs like Metal and Vulkan.
* **Makes Effective Use of Concurrency**: Can distribute single-frame workloads across multiple threads if necessary.

## Availability

### iOS

Impeller is currently available for preview on iOS. Users can enable it by passing `--enable-impeller` to the `flutter run` tool command or by adding the following under the top-level `<dict>` tag in an application's `Info.plist` file:
```
  <key>FLTEnableImpeller</key>
  <true/>
```
We are continuing to make improvements to iOS support, and if you encounter any slow frames or rendering fidelity issues with Impeller on iOS, please file an issue in our GitHub tracker with a small reproducible test case.

### Android

Android support is under active development, and is not yet ready for preview. On the `master` channel, it may not be working at tip-of-tree. However, users can get an indication of the direction that we're headed in by experimenting with it in the 3.7 stable release. To enable it on Android, either pass `--enable-impeller` to the `flutter run` tool command or by adding the following to your `AndroidManifest.xml` file under the `<application>` tag:
```
  <meta-data
    android:name="io.flutter.embedding.android.EnableImpeller"
    android:value="true" />
```

## Status

You can track the up-to-date status and future plans of Impeller by following along on the [GitHub project board](https://github.com/orgs/flutter/projects/21). However, here is a summary of recent progress.

We are increasingly confident that Impeller on iOS will meet the rendering needs of nearly all existing Flutter apps. As of the 3.7 release, Impeller on iOS supports all but a few features. The remaining gaps are as follows:
* Setting `Paint.isAntiAlias` to `false` is not yet implemented ([docs](https://api.flutter.dev/flutter/dart-ui/Paint/isAntiAlias.html)). ([#104721](https://github.com/flutter/flutter/issues/104721))
* ~~Setting `Paint.invertColors` to `true` is not yet implemented ([docs](https://api.flutter.dev/flutter/dart-ui/Paint/invertColors.html)). ([#109739](https://github.com/flutter/flutter/issues/109739))~~
  * Fixed but not yet in stable.
* Support for the `focal` argument to `Gradient.radial` is not yet implemented ([docs](https://api.flutter.dev/flutter/dart-ui/Gradient/Gradient.radial.html)). ([#113110](https://github.com/flutter/flutter/issues/113110))
* ~~Support for the `blendMode` argument to `Canvas.drawVertices` and `Canvas.drawAtlas` is not yet implemented ([docs](https://api.flutter.dev/flutter/dart-ui/Canvas/drawVertices.html)). ([#108047](https://github.com/flutter/flutter/issues/108047))~~
  * Fixed but not yet in stable.
* ~~Support for the `textureCoordinates` argument to the `Vertices` constructor is not yet implemented ([docs](https://api.flutter.dev/flutter/dart-ui/Vertices-class.html)). ([#109956](https://github.com/flutter/flutter/issues/109956))~~
  * Fixed but not yet in stable.
* ~~Setting `Paint.shader` in text styles is not yet implemented. ([#120003](https://github.com/flutter/flutter/issues/120003))~~
  * Fixed but not yet in stable.

We expect to close these gaps over the coming months. Users may also notice minor visual differences in rendering between Skia and Impeller. These minor differences may or may not be bugs, so please don’t hesitate to file issues.

On Android, we continue to make progress on a Vulkan backend for Impeller. Impeller is not yet ready for preview on Android, but we hope to share more about our progress there in a future release.

## Architecture

For detailed information about Impeller's design and architecture, please see the [README.md](https://github.com/flutter/engine/blob/main/impeller/README.md) file in the source tree.

### Documentation, References, and Additional Reading

* [Frequently Asked Questions](https://github.com/flutter/engine/blob/main/impeller/docs/faq.md)
* [Impellers Coordinate System](https://github.com/flutter/engine/blob/main/impeller/docs/coordinate_system.md)
* [How to Setup Xcode for GPU Frame Captures with Metal.](https://github.com/flutter/engine/blob/main/impeller/docs/xcode_frame_capture.md)
* [Learning to Read GPU Frame Captures](https://github.com/flutter/engine/blob/main/impeller/docs/read_frame_captures.md)
* [How to Enable Metal Validation for Command Line Apps.](https://github.com/flutter/engine/blob/main/impeller/docs/metal_validation.md)
* [How Impeller Works Around The Lack of Uniform Buffers in Open GL ES 2.0.](https://github.com/flutter/engine/blob/main/impeller/docs/ubo_gles2.md)
* [Guidance for writing efficient shaders](https://github.com/flutter/engine/blob/main/impeller/docs/shader_optimization.md)
* [How color blending works in Impeller](https://github.com/flutter/engine/blob/main/impeller/docs/blending.md)
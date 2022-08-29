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

Impeller is currently available for preview on iOS on the master channel. Users can enable it by passing `--enable-impeller` to the `flutter run` tool command or by adding the following under the top-level `<dict>` tag in an application's `Info.plist` file:
```
  <key>FLTEnableImpeller</key>
  <true/>
```
We are continuing to make improvements to iOS support, and if you encounter any slow frames or rendering fidelity issues with Impeller on iOS, please file an issue in our GitHub tracker with a small reproducible test case.

### Android

Android support is under active development, and is not yet ready for preview. On the master channel, it may not be working at tip-of-tree. However, users can get an indication of the direction that we're headed in by experimenting with it in the 3.3 stable release. To enable it on Android, either pass `--enable-impeller` to the `flutter run` tool command or by adding the following to your `AndroidManifest.xml` file under the `<application>` tag:
```
  <meta-data
    android:name="io.flutter.embedding.android.EnableImpeller"
    android:value="true" />
```

## Status

You can track the up-to-date status and future plans of Impeller by following along on the [GitHub project board](https://github.com/orgs/flutter/projects/21). However, here is a summary of recent progress.

### Stable channel

In the 3.0 stable release, we shared that Impeller was already able to meet the rendering needs of the [Flutter gallery](https://github.com/flutter/gallery), and invited users to give it a try. Since the 3.0 stable release, work on Impeller has continued at a fast pace, and master channel should be used to preview its capabilities. However in the 3.3 stable release, users should see the following features working on iOS. We:
* Added support for image filters such as gaussian blur, border mask blur, backdrops, etc..
* Added support for all blend modes including ones that cannot be supported via pipeline options (like luminosity, dodge, burn, etc. which require bespoke shaders to be portable).
* Added support for options on stroke rendering related to caps, joins, miter limits, etc..
* Allowed for the specification of vertex data directly to draw calls.
* Added a variety of image filtering options.

In addition to rendering improvements on iOS, in the 3.3 stable we have also added preliminary support for Android with [an OpenGL ES 2.0 backend](https://github.com/flutter/engine/pull/33084). While we are focusing the bulk of our efforts on iOS, the addition of an Android backend has helped to prove out Impeller’s architectural principles, as well as clarify the areas that will require investment in order to reach performance goals on Android. Going forward, Impeller's Android support is likely to be refactored to take advantage of Vulkan on devices where it is available.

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
## Best Practices(WIP)

### Runtime assertions

This best practice applies to the Flutter Engine which is built on C/C++. "\<Platform\> unopt" configurations are built with Dart, SKIA, Wasm and embedder assertions enabled. These builds are used in combination with unit and integration tests.

Unopt builds use [FML_DCHECK](https://cs.opensource.google/flutter/engine/+/master:fml/logging.h;l=86?q=FML_DCHECK&ss=flutter%2Fengine)
to enable additional checks across the engine repository. 

### Memory sanitizers

The Flutter Engine builds special versions called "\<Platform\> unopt" with [ASAN](https://clang.llvm.org/docs/AddressSanitizer.html)
and [LSAN](https://clang.llvm.org/docs/LeakSanitizer.html) enabled. The purpose of these builds is to identify memory errors
and leaks.

### Builds with sanitizers, tests and assertions enabled

This is the list of Flutter Engine builds enabling runtime assertions and memory sanitizer
in combinations with tests:

* [Linux unopt](https://ci.chromium.org/p/flutter/builders/prod/Linux%20Unopt)
* [Mac unopt](https://ci.chromium.org/p/flutter/builders/prod/Linux%20mac_unopt)
* [Windows unopt](https://ci.chromium.org/p/flutter/builders/prod/Windows%20Unopt)
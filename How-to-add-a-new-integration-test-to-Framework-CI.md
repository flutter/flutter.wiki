This wiki is for [Framework](https://github.com/flutter/flutter) CI, and is not applicable to other repositories like Engine, Packages. The integration test is referred to an end-to-end target/test presented in [Flutter build dashboard](https://flutter-dashboard.appspot.com/#/build), which is an one-on-one mapping to the entries listed in the [.ci.yaml](https://github.com/flutter/flutter/blob/master/.ci.yaml) file.

### Overview
Types of integration tests (based on how they are being executed):
* DeviceLab
  * Uses test harness: [`test_runner.dart`](https://github.com/flutter/flutter/blob/master/dev/devicelab/bin/test_runner.dart)
  * Relies on recipe: [`devicelab_drone.py`](https://flutter.googlesource.com/recipes/+/refs/heads/main/recipes/devicelab/devicelab_drone.py)
  * This consists of two types further
    * One needs a physical phone (a valid value for either `device_type` or `device_os` in [.ci.yaml](https://github.com/flutter/flutter/blob/master/.ci.yaml))
    * The other runs on a host only testbed (either `none` or not defined for both `device_type` or `device_os` in [.ci.yaml](https://github.com/flutter/flutter/blob/master/.ci.yaml))
* Shard
  * Uses test harness: [`test.dart`](https://github.com/flutter/flutter/blob/master/dev/bots/test.dart)
  * Relies on recipe: [`flutter_drone.py`](https://flutter.googlesource.com/recipes/+/refs/heads/main/recipes/flutter/flutter_drone.py)
  * A `shard` property is defined for these targets
* Others
  * most likely are specific targets used to test specific functionality
  * examples:
    * [firebaselab](https://github.com/flutter/flutter/blob/2d3166b7f9d94c8449fd7224c0b36787146434cd/.ci.yaml#L435)
    * [packaging](https://github.com/flutter/flutter/blob/2d3166b7f9d94c8449fd7224c0b36787146434cd/.ci.yaml#L529)
    * [docs](https://github.com/flutter/flutter/blob/2d3166b7f9d94c8449fd7224c0b36787146434cd/.ci.yaml#L5980)
    * [test_ownership](https://github.com/flutter/flutter/blob/2d3166b7f9d94c8449fd7224c0b36787146434cd/.ci.yaml#L944)
    * [pub_autoroller](https://github.com/flutter/flutter/blob/2d3166b7f9d94c8449fd7224c0b36787146434cd/.ci.yaml#L261)

The word `DeviceLab` initially was used to represent targets running in Flutter's self-maintained hardware lab where bots are connected with a physical device. Later it has been extended to represent targets that use the test harness `test_runner.dart` which is located under `dev/devicelab/bin`. All these targets need an entry defined under `dev/devicelab/bin/tasks`, and they include ones that do not need a physical device (known as host only tests).

`Shard` tests are using the test harness `test.dart`, which is expected to support targets that are shardable to run in parallel. However, people have been adding random tests as `Shard`, even though these tests are not feasible to shard. These tests have only a single shard running a block of scripts.

There is where overlap happens between `DeviceLab` and `Shard` and confusion occurs. For example a single shard test can also run under the `DeviceLab` test harness. 

### Where to add an integration test
Most likely, we can fit a new integration test to existing types, like `DeviceLab`, `Shard` or other case-by-case tests that use their own **`recipes`** in addition to `DeviceLab` and `Shard`, e.g. firebaselab, packaging, docs, etc. If your new test doesn't fit in any of these (very rarely), it may need a new recipe.

> [!NOTE]  
> **`Recipes`** are just python scripts detailing steps to setup env. and execute corresponding test harness. Different recipes basically mean different test harness with different environment setup.

For the two main types (`DeviceLab`/`Shard), if a new integration test that is not suitable for sharding, we should consider adding it as a `DeviceLab` targets instead of a `Shard` targets with a single shard.
### How to add an integration test as a `DeviceLab` target

Please refer to how to write a [`DeviceLab` test](https://github.com/flutter/flutter/tree/master/dev/devicelab#writing-tests) and how to add it to [continuous integration](https://github.com/flutter/flutter/tree/master/dev/devicelab#adding-tests-to-continuous-integration).

Quick steps:
* creates a test file under `dev/devicelab/bin/tasks/<test>.dart`
* adds a new [.ci.yaml](https://github.com/flutter/flutter/blob/master/.ci.yaml) entry by mirroring an existing target with `recipe: devicelab_drone` (see .ci.yaml [readme](https://github.com/flutter/cocoon/blob/main/CI_YAML.md))
  * begins with `bringup: true`
  * removes `bringup: true` after validated in post-submit CI (in staging pool).
* adds an ownership entry to [TESTOWNERS](https://github.com/flutter/flutter/blob/master/TESTOWNERS)
* duplicates entries for multiple platforms if needed

### How to add an integration test as a `Shard` target

Please refer to [steps-to-add-a-new-framework-test-shard](https://github.com/flutter/flutter/wiki/Adding-a-new-Test-Shard#steps-to-add-a-new-framework-test-shard).

## How to add an integration tests with Android Emulator Support

In this section we will slowly build a new target for the linux platform that will run in the Devicelab with an Android Emulator.

## Adding a new Target

### Name and Platform

There are two main ways to add a test in the Framework Repository with Android Emulators right out of the box. Via the DeviceLab recipe or the Shard recipe. In both cases you will not have to do anything on the recipe side of the code as simply specifying the configuration will allow you to create an Android Emulator on demand. Using other custom tests will possibly require changes in the recipes repository.

When adding a new target you must make sure that the target platform is Linux. This is done through the name of the target. Currently there are a few platforms already defined in the .ci.yaml file that you can take advantage of, I would recommend the linux, linux_android, linux_pixel_pro7 or linux_samsung_a02. It would probably be best to start with the linux platform definition first depending on your needs.

This means that you can define your new target as something like:

```yaml
- name: linux new_test_to_add
```

This tells the CI that you want to use the linux platform and your test is named 'new_test_to_add.' See [.ci.yaml] (https://github.com/flutter/cocoon/blob/main/CI_YAML.md) for more details.

### Target Dimensions

When creating a test to run in the “devicelab as host only”* you will need to add a “dimensions” field to the target at the top level. This is a way to tell the LUCI framework that we need a specific machine that supports the virtualization necessary to run an emulator. 

You will need to add the following dimensions:

```yaml
dimensions:
  kvm: "1",
  cores: "8"
```

It is important to note that the platform definition is inherited by the target definition and some of these dimensions may already be defined there. If that is the case then you can safely omit them here.

So if we are building a new target for the Devicelab with emulator support our target should look like this:

```yaml
- name: linux new_test_to_add
  dimensions:
    kvm: "1"
    cores: "8"
```

### Specifying No Attached Device

The next thing needed is to tell the CI framework that we would like to run without an attached device. This is done by specifying the device_type in the properties of the target.

Adding this the new target should look like this:

```yaml
- name: linux new_test_to_add
  dimensions:
    kvm: "1"
    cores: "8"
  properties:
    device_type: "none"
```

### Specifying API Level

Finally in order to tell the CI to generate an Android emulator for the test you need to tell it which virtual device api level to use. This is done by adding a dependency for the api level as so:

```yaml
- name: linux new_test_to_add
  dimensions:
    kvm: "1"
    cores: "8"
  properties:
    device_type: "none"
    dependencies: >-
      [
        {"dependency": "android_virtual_device", "version": "34"}
      ]
```

These three things are common to all emulator tests running within the framework repository whether it is a Devicelab test or a Shard test. the difference is the recipe that is used which is described above (`devicelab/devicelab_drone` for devicelab or `flutter/flutter_drone` for shard tests). 

The dimensions are a way to use the correct machine type with the supported virtualization, the dependency on the android_virtual_device tells the recipes framework that an emulator was requested and which api level to use and finally the device_type tells it to use a machine without a connected device. This will avoid issues with multiple devices found during testing.

### Putting it all Together

So finally let us assume that we added a new Devicelab test called the 'new_test_to_add' and that we already have our test file added into the flutter repo. Using the above we have the following target:

```yaml
- name: Linux new_test_to_add
    recipe: devicelab/devicelab_drone
    dimensions:
      kvm: "1"
      cores: "8"
    properties:
      device_type: "none"
      tags: >
        ["devicelab", "linux"]
      task_name: new_test_to_add
      dependencies: >-
        [
          {"dependency": "android_virtual_device", "version": "34"}
        ]
```

You will notice that task_name is new and the tags are new. The task_name tests the devicelab_drone recipe the name of your test script (minus the .dart suffix) and the tags are set to "devicelab" and "linux." The tags allow infra to perform statistical analysis based on these in order to monitor SLO for task times, execution time as well as many other metrics.

The above target can be added and run assuming there exists a new_test_to_add.dart file in the flutter repo. There are a many other options that can be added to the target in order to do more things with the CI for your particular test. 
 

_If you've already built the engine and have the configuration set up but merely need a refresher on
actually compiling the code, see [[Compiling the engine]]._

_If you are checking these instructions to refresh your memory and your fork of the engine is stale, 
make sure to merge up to HEAD before doing a `gclient sync`._

# Getting dependencies

Make sure you have the following dependencies available:

 * A Linux, macOS, or Windows host
     * Linux supports cross-compiling artifacts for Android and Fuchsia, but not iOS.
     * macOS supports cross-compiling artifacts for Android and iOS.
     * Windows doesn't support cross-compiling artifacts for any of Android, Fuchsia, or iOS.
 * `git` (used for source version control).
 * An ssh client (used to authenticate with GitHub).
 * `python3` (used by many of our tools, including `gclient`).
 * **Chromium's
   [depot_tools](https://commondatastorage.googleapis.com/chrome-infra-docs/flat/depot_tools/docs/html/depot_tools_tutorial.html#_setting_up)**
    * Add the `depot_tools` directory to the *front* of your `PATH`.
 * On macOS and Linux: `curl` and `unzip` (used by `gclient sync`).
 * On Windows:
   - Visual Studio 2017 or later (required for non-Googlers only).
   - [Windows 10 SDK](https://developer.microsoft.com/en-us/windows/downloads/windows-sdk/) (required for non-Googlers only). Be sure to install the "Debugging Tools for Windows" feature.
 * On macOS: 
   - Install the latest Xcode.
   - On Apple Silicon arm64 Macs, install the Rosetta translation environment by running `softwareupdate --install-rosetta`.
 * Recommended for Googlers: Goma for distributed builds. See more on this below.

You do not need to install [Dart](https://www.dartlang.org/downloads/linux.html).
A Dart toolchain is automatically downloaded as part of the "Getting the source"
step. Similarly for the Android SDK, it is downloaded by the `gclient sync` step below.

## Getting the source

Run the following steps to set up your environment:

1. Configure your machine with an SSH key that is known to github by
   following the directions [here](https://help.github.com/articles/generating-ssh-keys/).
1. Fork `https://github.com/flutter/engine` into your own GitHub account. Do not clone
   it locally. `gclient` will do that for you in a later step.
1. Non-Googler Windows users should set the following environment variables to point
   `depot_tools` to their Visual Studio installation directory:
   * `DEPOT_TOOLS_WIN_TOOLCHAIN=0`
   * `GYP_MSVS_OVERRIDE_PATH=C:\Program Files\Microsoft Visual Studio\2022\Community` (use the path of your installation)
1. Create an empty directory called `engine` for your copy of the repository and
   `cd` into it.
1. Create a `.gclient` file in the `engine` directory with the
   following contents, replacing `<your_name_here>` with your GitHub
   account name:
   ```python
   solutions = [
     {
       "managed": False,
       "name": "src/flutter",
       "url": "git@github.com:<your_name_here>/engine.git",
       "custom_deps": {},
       "deps_file": "DEPS",
       "safesync_url": "",
     },
   ]
   ```
   If you plan to build the Web engine, you should add the following to your `.gclient` file:
   ```python
   solutions = [
     {
       # Same as above...
       "custom_vars": {
         "download_emsdk": True,
       },
     },
   ]
   ```
1. `gclient sync` in that directory. On Windows, `gclient sync` must be run as Administrator due to [this issue](https://github.com/flutter/flutter/issues/94580). This will fetch all the source code
   that Flutter depends on. Avoid interrupting this script, as doing so
   can leave your
   repository in an inconsistent state that is tedious to clean up.
   (This step automatically runs `git clone`, among other things.)
   If this step fails, try merging up to HEAD (or at least a very recent engine commit). Sometimes
   repositories this step tries to fetch are renamed or deleted, so older versions of the engine
   may no longer be able to fetch them.

   If this fails with an error such as `Invalid authentication credentials`, check if you have
   stale credentials in your `~/.gitcookies` file.

1. Add a remote for the upstream repository:
   - `cd src/flutter` (This was created in your `engine` directory
   by `gclient sync`.)
   - `git remote add upstream git@github.com:flutter/engine.git` (So
   that you fetch from the master `flutter/engine` repository, not
   your clone, when running `git fetch` et al.)
   - `git remote rm origin` (Remove the old `origin` so we can replace it.)
   - `git remote add origin git@github.com:<your github id>/engine.git`
   - `cd ..` (Return to the `src` directory that `gclient sync` created
   in your `engine` directory.)
1. If you're on Linux, you may need to use your distro's package
   manager to ensure these dependencies are installed:
  `pkg-config`, and `freetype2-dev`. For example, on a system using
   `apt`, you'd run:
   - `sudo apt install pkg-config freetype2-dev`
1. If you're on Mac:
    - install Oracle's Java JDK, version 1.8 or later
1. If you're planning on working on the
    [buildroot](https://github.com/flutter/buildroot) repository as
    well, and have a local checkout of that repository, run the
    following commands in the `src` directory to update your git
    remotes accordingly:
    ```bash
    git remote rename origin upstream
    git remote add origin git@github.com:<your_name_here>/buildroot.git
    ```

## Setting up Goma

For Googlers, Goma (go/ma) is a distributed compiler service that can vastly speed up build
times. There are two ways to get Goma and use it in the Engine build:
1. Manage Goma with a script (recommended).
2. Set an additional variable in your `.gclient` file, which will have `gclient` download and launch Goma for you.

### Manage Goma with a script (recommended)

A whole host of problems can occur when configuring Goma. For example:
* It's easy to wind up inadvertently launching Chromium's version of Goma because it ships with `depot_tools`.
* Certain environment variables are also required for remote builds to work on MacOS, otherwise Goma will silently fallback to slow building in the background.
* If you've accidentally launched the wrong version of Goma and are trying to start the correct one, the correct version of Goma will fail to launch -- Goma's launch script prints a message warning about this, but it's easy to miss in the sea of logs.

The following script automatically fetches/updates/launches the correct version of Goma.
Simply place the function in your `.bashrc` or `.zshrc`, and then run `run_goma` in the terminal you'll be using to build Flutter Engine.

If Goma stops working correctly for any reason, just re-run the command: `run_goma`

```bash
###############################################################################
## An idempotent command to automatically fetch and launch the correct Goma
## distribution for building Flutter Engine.
## 
## Simply place this in your `.bashrc` or `.zshrc` and run `run_goma` in the
## terminal you intend to use when building Flutter Engine.
##
function run_goma {
  set -x

  # Customize this to where you would like Goma to be installed.
  export GOMA_DIR="$HOME/flutter_goma"

  # Download client. Assumes cipd from depot_tools is on path.
  if [[ "$(uname)" == "Darwin" && "$(uname -m)" == "arm64" ]]
  then
    # NOTE: There is no arm64 Mac distribution of Goma, so we need to
    #       explicitly use the `mac-amd64` package instead of
    #       `${platform}` if running an Apple Silicon Mac.
    echo 'fuchsia/third_party/goma/client/mac-amd64  integration' | cipd ensure -ensure-file - -root "$GOMA_DIR"
  else
    echo 'fuchsia/third_party/goma/client/${platform}  integration' | cipd ensure -ensure-file - -root "$GOMA_DIR"
  fi

  # Kill Goma if it's currently running.
  killall compiler_proxy

  # Authenticate
  "$GOMA_DIR/goma_auth" login

  # Start Goma
  GOMA_LOCAL_OUTPUT_CACHE_DIR="$GOMA_DIR/.goma_cache" "$GOMA_DIR/goma_ctl.py" ensure_start

  # On macOS, have the build access xcode through symlinks in the build root. Required for goma builds to work.
  if [[ "$(uname)" == "Darwin" ]]
    then export FLUTTER_GOMA_CREATE_XCODE_SYMLINKS=1
  fi
}
```

### `.gclient` variable

If you add the following to your `.gclient` file, `gclient sync` will download the
correct version and ensure that `goma` has started when doing a build.

```python
solutions = [
  {
    # Same as above...
    "custom_vars": {
      "use_cipd_goma": True,
    },
  },
]
```

### Hints

  - If you installed goma manually, you may need to update it manually when the Engine's clang
    toolchain is updated.
  - If you installed goma using the gclient variable, you may need to manually authenticate
    by invoking the `gclient_auth.py` script.
  - If you run into errors regarding too many open file handles, follow the directions in the
    _How to install goma_ sections of [go/ma](http://go/ma).
  - If you run into `compiler binary hash mismatch` errors and local fallback builds while
    trying to build using Goma, then Goma is most likely using an RBE that doesn't host the
    compiler binaries that Flutter Engine supports building with. Try setting the following
    environment variables to use Fuchsia's RBE and then restart Goma:
    ```bash
    export GOMA_SERVER_HOST=rbe-prod1.endpoints.fuchsia-infra-goma-prod.cloud.goog
    export GOMA_SERVER_PORT=443
    ```

## Next steps:

 * [[Compiling the engine]] explains how to actually get builds, now that you have the code.
 * [[The flutter tool]] has a section explaining how to use custom engine builds.
 * [[Signing commits]], to configure your environment to securely sign your commits.

## Editor autocomplete support

### Xcode [Objective-C++]

On Mac, you can simply use Xcode (e.g., `open out/host_debug_unopt/products.xcodeproj`).

### VSCode with C/C++ Intellisense [C/C++]

VSCode can provide some IDE features using the [C/C++ extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools). It will provide basic support on install without needing any additional configuration. There will probably be some issues, like header not found errors and incorrect jump to definitions.

Intellisense can also use our `compile_commands.json` for more robust functionality. Either symlink `src/out/compile_commands.json` to the project root at `src` or provide an absolute path to it in the `c_cpp_properties.json` config file. See ["compile commands" in the c_cpp_properties.json reference](https://code.visualstudio.com/docs/cpp/c-cpp-properties-schema-reference). This will likely resolve the basic issues mentioned above.

For example, in `src/.vscode/settings.json`:

```json
{
  "clangd.path": "/Users/{{NAME}}/Developer/engine/src/buildtools/mac-arm64/clang/bin/clangd",
  "clangd.arguments": [
    "--compile-commands-dir=/Users/{{NAME}}/Developer/engine/src/out/host_debug_unopt_arm64"
  ],
  "clang-format.executable": "/Users/{{NAME}}/Developer/engine/src/buildtools/mac-arm64/clang/bin/clang-format"
}
```

... which is built with:

```shell
# M1 Mac (host_debug_unopt_arm64)
./tools/gn --unopt --mac-cpu arm64 --enable-impeller-vulkan --enable-impeller-opengles --enable-unittests
```

For adding IDE support to the Java code in the engine with VSCode, see ["Using VSCode as an IDE for the Android Embedding"](https://github.com/flutter/flutter/wiki/Setting-up-the-Engine-development-environment#using-vscode-as-an-ide-for-the-android-embedding-java).

## Zed Editor

[Zed](https://zed.dev/) can be used to edit C++ code in the Engine. To enable analysis and auto-completion, symlink `src/out/compile_commands.json` to the project root at `src`.

### cquery/ccls (multiple editors) [C/C++/Objective-C++]

Alternatively, [cquery](https://github.com/cquery-project/cquery) and a derivative [ccls](https://github.com/MaskRay/ccls) are highly scalable C/C++/Objective-C language server that supports IDE features like go-to-definition, call hierarchy, autocomplete, find reference etc that works reasonably well with our engine repo. 

They(https://github.com/cquery-project/cquery/wiki/Editor-configuration) [supports](https://github.com/MaskRay/ccls/wiki/Editor-Configuration) editors like VSCode, emacs, vim etc. 

To set up:
1. Install cquery
    1. `brew install cquery` or `brew install ccls` on osx; or
    1. [Build from source](https://github.com/cquery-project/cquery/wiki/Getting-started)
1. Generate compile_commands.json which our GN tool already does such as via `src/flutter/tools/gn --ios --unoptimized` 
1. Install an editor extension such as [VSCode-cquery](https://marketplace.visualstudio.com/items?itemName=cquery-project.cquery) or [vscode-ccls](https://marketplace.visualstudio.com/items?itemName=ccls-project.ccls)
    1. VSCode-query and vscode-ccls requires the compile_commands.json to be at the project root. Copy or symlink `src/out/compile_commands.json` to `src/` or `src/flutter` depending on which folder you want to open.
    1. Follow [Setting up the extension](https://github.com/cquery-project/cquery/wiki/Visual-Studio-Code#setting-up-the-extension) to configure VSCode-query.

![](https://media.giphy.com/media/xjIrToRDVvMPvjkBcl/giphy.gif)

### Using VSCode as an IDE for the Android Embedding [Java]

1. Install the extensions vscjava.vscode-java-pack and vscjava.vscode-java-dependency. 

1. Right click on the `shell/platform/android` folder in the engine source and click on `Add Folder to Java Source Path`. This creates an anonymous workspace and turns those files from ["syntax mode"](https://code.visualstudio.com/docs/java/java-project#_syntax-mode) to "compile mode". At this point, you should see a lot of errors since none of the external imports are found. 

1. Find the "Java Dependencies" pane in your Explorer view. Use the "Explorer: Focus on Java Dependencies View" command if hidden. 

1. Refresh the view and find the "flutter_*" project. There should be a "_/shell/platform/android" source folder there. 

1. In the "Referenced Libraries" sibling node, click the + button, navigate to `engine/src/third_party/android_embedding_dependencies` and add the entire folder. This is the equivalent of adding 
    ```
    "java.project.referencedLibraries": [
      "{path to engine}/src/third_party/android_embedding_dependencies/lib/**/*.jar"
    ]
    ```
    to your VSCode's settings.json for your user or for your workspace.

1. If you previously had a `shell/platform/android/.classpath`, delete it. 

## VSCode Additional Useful Configuration

1. Create [snippets](https://code.visualstudio.com/docs/editor/userdefinedsnippets) for header files with [this configuration](https://github.com/chromium/chromium/blob/master/tools/vscode/settings.json5). This will let you use `hdr` keyboard macro to create the boiler plate header code. Also consider some of [these settings](https://github.com/chromium/chromium/blob/master/tools/vscode/settings.json5) and [more tips](https://chromium.googlesource.com/chromium/src/+show/lkgr/docs/vscode.md).

2. To format GN files on save, [consider using this extension](https://marketplace.visualstudio.com/items?itemName=persidskiy.vscode-gnformat).
## Building the AAR

```
./gradlew assembleDebug
# or
./gradlew assembleRelease
```

Produces `build/outputs/aar/libusbdac-{debug,release}.aar`.

Needs the Android NDK (CMake 3.22.1+) on `PATH` or resolvable by the
Android Gradle Plugin, for the native isochronous transfer layer
(`src/main/cpp/usb_native.cpp`). If `cmake` isn't already on `PATH`
outside Android Studio's bundled environment, prefix the Gradle
invocation, e.g.:

```
PATH="$ANDROID_SDK_ROOT/cmake/3.22.1/bin:$PATH" ./gradlew assembleRelease
```

`./gradlew clean` also purges the native-build cache, so the same `PATH`
prefix is needed again on the next build after a clean.

The project pins its own Kotlin Gradle Plugin version in
`buildscript { dependencies {} }` (not just the `kotlin-stdlib`
dependency version), which is what makes `./gradlew assembleRelease`
work standalone from this repo's root rather than only when built as a
submodule of a consuming project that happens to pull a compatible KGP
version onto the whole build's classpath.

## Tests

Unit tests live under `src/test`; native-transfer-layer tests live under
`native-test/`. Run the JVM unit test suite with:

```
./gradlew test
```

## Publishing (JitPack)

Releases are published via [JitPack](https://jitpack.io/#ostrichbat2k/libusbdac)
from `v*.*.*` tags — `jitpack.yml` pins the JDK and installs the
NDK/cmake via `sdkmanager`. `.github/workflows/release.yml` builds and
tests on a tag push and attaches the release AAR to the corresponding
GitHub Release. To verify the Maven artifact locally before tagging:

```
./gradlew publishToMavenLocal
```

See [[Usage]] for how a consuming project pulls a published version, and
[[Features and Status]] for the pre-1.0 versioning policy that governs
what a given tag actually promises.

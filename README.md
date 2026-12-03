# freebsd-distfiles

Supplemental distfiles for unofficial FreeBSD ports of `lang/dart` and
`devel/flutter`. They are not published by the FreeBSD project or by Google.

Most of the sources of these ports come from GitHub archives listed in each
port's `Makefile`. The files here, attached to the
[releases](../../releases), hold the rest.

| Release | File | Bytes | SHA256 |
|---|---|---|---|
| `dart-3.14.2` | `dart-sdk-3.14.2-extras.tar.xz` | 62046856 | `409f8f57a7992517c981cede13f11fba5bd0b6e210fb837261d69e953c878883` |
| `dart-3.14.1` | `dart-sdk-3.14.1-extras.tar.xz` | 62060320 | `8e4c09a008cd895eae31240d23afda26576342e8fbb5ca91c52cd1cdb111e3bc` |
| `flutter-3.50.1` | `flutter-3.50.1-extras.tar.xz` | 165386960 | `1e8defbc6b5d920a0923549dae1a62357be66ad45685b89013c9dab54b74010a` |

Each release also has a `.revisions` file, a copy of the `REVISIONS` file inside
the archive, which records where the third-party sources and the DevTools
package were taken from. The scripts that make the archives are not published
here.

## Contents

### `dart-sdk-<version>-extras.tar.xz`

- `icu` and `zlib`, from `chromium.googlesource.com`.
- The DevTools web application, the package
  `dart/third_party/flutter/devtools` of Chrome's package service.
- `.dart_tool/package_config.json`, generated from the sources.
- `dill/`: two kernel files (`bootstrap_compile_platform.dill` and
  `bootstrap_gen_kernel.dill`) compiled from the Dart SDK sources of the same version and the
  packages they depend on, so that the port builds without a Dart SDK.

### `flutter-3.50.1-extras.tar.xz`

- The engine dependencies GitHub does not mirror, from `*.googlesource.com`:
  abseil-cpp, angle, freetype2, glslang, icu, libcxx, libcxxabi, libjpeg-turbo,
  libpng, libtess2, llvm_libc, pyyaml, rapidjson, shaderc, sqlite, swiftshader,
  vulkan-deps and zlib.
- The DevTools web application, as above.
- The pub.dev packages the `flutter` tool is built from, and a
  `packages/flutter_tools/pubspec.lock` generated from its `pubspec.yaml`.

## Licenses

The third-party sources and packages are not modified; version control metadata
is left out. Each component keeps its own license, in its directory of the
archive. The licenses of what the DevTools web application bundles are in its
`assets/NOTICES`.

The kernel files in `dill/` are built from the Dart SDK, whose license is in
[LICENSE.dart-sdk](LICENSE.dart-sdk); the packages compiled into them keep their
own licenses, found with their sources.

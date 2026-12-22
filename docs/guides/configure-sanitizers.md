# Configure sanitizers

This guide is for Bazel consumers who configure C++ toolchains. Follow it to
register the sanitizer features, enable a sanitizer for a build or test, and
verify the setup. It covers configuration, not the full runtime, suppression,
or compiler-flag reference.

## Before you begin

Make sure your workspace uses Bzlmod and has a registered C++ toolchain that
accepts custom feature labels through `extra_known_features`.

The repository's sanitizer tests use Bazel 8.8.2,
`score_bazel_cpp_toolchains` 1.1.0, `score_bazel_platforms` 1.3.0,
`toolchains_llvm` 1.8.0, GCC 12.2.0, and Clang 22.1.7. These are test
versions, not minimum requirements.

To configure and verify a sanitizer, follow these steps:

1. Register the sanitizer features in your C++ toolchain's
   `extra_known_features`.
2. Make the sanitizer config declarations available in your workspace's
   `.bazelrc`.
3. Select the matching toolchain for each build or test command.
4. If you use GCC for UBSan, define a GCC-specific config.
5. Choose a sanitizer config.
6. Run the matching test command and confirm that Bazel reports the selected
   tests as passed.

## Register sanitizer features

Add the policy module and the toolchain modules to your `MODULE.bazel`. The
following example uses the repository's tested dependency versions:

```starlark
module(name = "sanitizer_example")
bazel_dep(name = "score_cpp_policies")
bazel_dep(name = "score_bazel_platforms", version = "1.3.0")
bazel_dep(name = "score_bazel_cpp_toolchains", version = "1.1.0")
bazel_dep(name = "toolchains_llvm", version = "1.8.0")

gcc = use_extension(
    "@score_bazel_cpp_toolchains//extensions:gcc.bzl",
    "gcc",
)
gcc.toolchain(
    name = "score_gcc_x86_64_toolchain_fi",
    extra_known_features = [
        "@score_cpp_policies//sanitizers/features:debug_symbols",
        "@score_cpp_policies//sanitizers/features:asan",
        "@score_cpp_policies//sanitizers/features:ubsan_base",
        "@score_cpp_policies//sanitizers/features:ubsan_gcc",
        "@score_cpp_policies//sanitizers/features:lsan",
        "@score_cpp_policies//sanitizers/features:tsan",
    ],
    target_cpu = "x86_64",
    target_os = "linux",
    use_base_constraints_only = True,
    use_default_package = True,
    version = "12.2.0",
)

llvm = use_extension(
    "@toolchains_llvm//toolchain/extensions:llvm.bzl",
    "llvm",
)
llvm.toolchain(
    extra_known_features = [
        "@score_cpp_policies//sanitizers/features:debug_symbols",
        "@score_cpp_policies//sanitizers/features:asan",
        "@score_cpp_policies//sanitizers/features:ubsan_base",
        "@score_cpp_policies//sanitizers/features:ubsan_clang",
        "@score_cpp_policies//sanitizers/features:lsan",
        "@score_cpp_policies//sanitizers/features:tsan",
        "@score_cpp_policies//sanitizers/features:tysan",
    ],
    llvm_version = "22.1.7",
)

use_repo(gcc, "score_gcc_x86_64_toolchain_fi")
use_repo(llvm, "llvm_toolchain")
```

Keep the toolchain registration that matches your compiler. Register
`ubsan_gcc` for GCC or `ubsan_clang` for Clang; do not register both variants
in the same toolchain. The repository test workspace registers TySan only with
Clang.

`extra_known_features` adds features to the toolchain's known-feature set; a
feature does not need to declare `implies`. If a known feature declares implied
features, each implied feature must also be in that set. The toolchain does not
add missing implied features automatically.

Both `ubsan_gcc` and `ubsan_clang` imply `ubsan_base`, which supplies the common
UBSan flags. Since `ubsan_base` is not a built-in toolchain feature, add it to
`extra_known_features` alongside the compiler-specific feature. When you enable
`score_ubsan_gcc` or `score_ubsan_clang`, Bazel activates `score_ubsan_base`
through that implication. You do not need to enable the base feature
separately.

Registering features makes them available to the toolchain; it does not enable
them.

## Add the sanitizer configs

Make the config declarations in the exported
`sanitizers/sanitizers.bazelrc` available in your workspace's `.bazelrc`.
Import the file if your workspace has a stable path to it; otherwise copy its
config declarations into `.bazelrc`.

The policy configs select compiler features and set the sanitizer flags. Your
workspace must also select a toolchain that registers those features. The
policy config file does not select a toolchain. Pass the matching toolchain
target with `--extra_toolchains` on each build or test command:

- For Clang, use `@llvm_toolchain//:cc-toolchain-x86_64-linux`.
- For GCC, use `@score_gcc_x86_64_toolchain_fi//:x86_64-linux`.

The repository test workspace selects the LLVM toolchain for the standard
sanitizer configs.

## Enable a sanitizer

Use the following `--config` aliases after you add their declarations to
`.bazelrc`:

| Sanitizer or combination | Config | Toolchain notes |
| --- | --- | --- |
| ASan | `--config=asan` | GCC or Clang |
| UBSan | `--config=ubsan` | Clang; the alias selects `score_ubsan_clang` |
| LSan | `--config=lsan` | GCC or Clang |
| TSan | `--config=tsan` | GCC or Clang |
| TySan | `--config=tysan` | Clang in the repository tests |
| ASan + UBSan + LSan | `--config=asan_ubsan_lsan` | Clang; includes the UBSan alias |
| TSan + UBSan | `--config=tsan_ubsan` | Clang; includes the UBSan alias |

For example, run a test target with the ASan, UBSan, and LSan configuration
using the Clang toolchain:

```bash
bazel test \
  --config=asan_ubsan_lsan \
  --extra_toolchains \
  @llvm_toolchain//:cc-toolchain-x86_64-linux \
  //...
```

The sanitizer configs add the policy's test wrapper, which loads the runtime
environment files for the active sanitizers.

## Configure UBSan with GCC

The shipped `ubsan` alias selects the Clang feature. If you use GCC, define a
GCC-specific config in your workspace `.bazelrc`:

```text
build:gcc_ubsan --features=score_ubsan_gcc
build:gcc_ubsan --@score_cpp_policies//sanitizers/flags:ubsan=True
build:gcc_ubsan --platform_suffix=gcc_ubsan
build:gcc_ubsan --config=with_debug_symbols
test:gcc_ubsan --run_under=@score_cpp_policies//sanitizers:wrapper
```

Run tests with the GCC toolchain selected:

```bash
bazel test \
  --config=gcc_ubsan \
  --extra_toolchains \
  @score_gcc_x86_64_toolchain_fi//:x86_64-linux \
  //...
```

## Avoid incompatible combinations

Do not combine ASan with TSan or TySan, LSan with TSan or TySan, or TSan with
TySan. The sanitizer features declare these pairs mutually exclusive, so Bazel
rejects them during C++ feature configuration.

## Verify the configuration

From the repository's `tests/` directory, run the standard sanitizer suites.
Its `.bazelrc` selects the LLVM toolchain for these configs:

```bash
bazel test --config=asan_ubsan_lsan //...
bazel test --config=tsan_ubsan //...
```

To verify the TySan config and runtime check, run:

```bash
bazel test --config=tysan //:tysan_fail
```

Each command passes when Bazel reports the selected tests as passed.

## What's next

Choose a sanitizer config that matches your toolchain. If a target is
incompatible with a sanitizer, use the policy's compatibility constraints to
exclude it from that configuration.

# Get started with C++ policies

If you use a Bazel C++ toolchain, this guide shows you how to add the
`score_cpp_policies` GCC warning feature to an existing C++ workspace. Register
a GCC toolchain, enable the minimal warning set by default from `MODULE.bazel`,
and verify that Bazel passes the warning flags to the compiler. The example
uses GCC 15.3.0 but does not require that version. This quick start covers
Linux on x86_64; it does not cover the full warning configuration or sanitizer
setup.

The warning features in this module target GCC. The sanitizer feature set
covers GCC and Clang, with support varying by sanitizer; see
[Configure sanitizers](guides/configure-sanitizers.md) for compiler-specific
setup.

## Before you begin

Make sure you have:

- Bazel 8.8.2, the version used by the repository's tests. This is a tested
  version, not a stated minimum.
- An existing Bzlmod-enabled workspace with a `MODULE.bazel` file and at least
  one C++ target.
- A Bazel registry that provides the `score_cpp_policies` version you plan to
  use.

The example uses `score_bazel_cpp_toolchains` 1.1.0 and
`score_bazel_platforms` 1.3.0.

## Add and verify minimal warnings

The following excerpt is not a complete `MODULE.bazel` file. Merge it into
your existing file and keep its `module()` declaration.

To register and verify the warning feature, follow these steps:

1. Add the policy module, toolchain modules, and GCC toolchain extension to
   your workspace's `MODULE.bazel`. This example registers the minimal warning
   feature for GCC on Linux x86_64 and uses GCC 15.3.0; choose a version
   appropriate for your environment:

   ```starlark
   bazel_dep(name = "score_cpp_policies", version = "POLICY_VERSION")
   bazel_dep(name = "score_bazel_platforms", version = "1.3.0")
   bazel_dep(name = "score_bazel_cpp_toolchains", version = "1.1.0")

   gcc = use_extension(
       "@score_bazel_cpp_toolchains//extensions:gcc.bzl",
       "gcc",
   )
   gcc.toolchain(
       name = "score_gcc_toolchain_15",
       extra_known_features = [
           "@score_cpp_policies//warnings/gcc/features:minimal_warnings",
       ],
       extra_enabled_features = [
           "@score_cpp_policies//warnings/gcc/features:minimal_warnings",
       ],
       target_cpu = "x86_64",
       target_os = "linux",
       use_default_package = True,
       version = "15.3.0",
   )
   use_repo(gcc, "score_gcc_toolchain_15")
   ```

   Replace `POLICY_VERSION` with a `score_cpp_policies` release available from
   your registry. Registering `minimal_warnings` makes it available to the
   toolchain, and `extra_enabled_features` enables it by default whenever this
   toolchain is selected. If you choose a GCC version other than 15.3.0,
   update the `version` value and use the matching platform and toolchain
   labels in the build command.

2. From your workspace root, build your C++ targets with the generated
   toolchain. The `minimal_warnings` feature is enabled by the toolchain
   configuration:

   ```bash
   bazel build \
     --host_platform \
     @score_bazel_platforms//:x86_64-linux-gcc_15.3.0-posix \
     --extra_toolchains \
     @score_gcc_toolchain_15//:x86_64-linux-gcc_15.3.0 \
     //...
   ```

3. Confirm that Bazel reports `Build completed successfully`.
4. Optional: To inspect the compiler commands, rerun the build with
   `--subcommands`. Confirm that the C++ compile commands include
   `-Wcast-align`, which is part of the minimal warning set. The default
   toolchain may also pass `-Wall`, so `-Wall` alone does not confirm that
   `minimal_warnings` is active.

## What's next

- See [Configure GCC warnings](guides/configure-gcc-warnings.md) to enable
  stricter warning levels or treat warnings as errors.
- See [Configure sanitizers](guides/configure-sanitizers.md) to configure
  sanitizer features.

# Configure GCC warnings

This guide is for Bazel consumers who configure GCC toolchains. Follow it to
register and enable the warning features provided by `score_cpp_policies`.
It covers feature setup and activation, not the complete list of compiler
flags.

## Before you begin

Make sure your workspace uses Bzlmod and has a registered GCC toolchain from
`score_bazel_cpp_toolchains`. The toolchain must accept custom feature labels
through `extra_known_features`.

The policy defines warning arguments for Linux and QNX. The repository's
warning-feature tests use `score_bazel_cpp_toolchains` 1.1.0 and GCC 15.3.0.
GCC 15.3.0 is the test toolchain version, not a requirement for using the
warning features.

To configure and verify a warning level, follow these steps:

1. Register the warning features in the GCC toolchain.
2. Select that toolchain for your build or test.
3. Enable a warning level.
4. Optional: Treat warnings as errors.
5. Verify the configuration.

## Register the warning features

Add the warning feature labels to your GCC toolchain's `extra_known_features`
in `MODULE.bazel`. The following example matches the repository's tested GCC
target settings and uses the tested `score_bazel_cpp_toolchains` 1.1.0
release. It uses GCC 15.3.0 as an example; choose a toolchain version
appropriate for your environment:

```starlark
module(name = "gcc_warnings_example")
bazel_dep(name = "score_cpp_policies")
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
        "@score_cpp_policies//warnings/gcc/features:strict_warnings",
        "@score_cpp_policies//warnings/gcc/features:all_wall_warnings",
        "@score_cpp_policies//warnings/gcc/features:warnings_as_errors",
    ],
    target_cpu = "x86_64",
    target_os = "linux",
    use_default_package = True,
    version = "15.3.0",
)
use_repo(gcc, "score_gcc_toolchain_15")
```

The GCC version and target settings in this example match the repository tests.
GCC 15.3.0 is not a requirement imposed by the policy. Registering a feature
makes it available to the toolchain; it does not enable the feature.

## Select the toolchain

Select the generated GCC toolchain when you build or test. For the GCC 15.3.0
example above, use these platform and toolchain settings:

```text
--host_platform @score_bazel_platforms//:x86_64-linux-gcc_15.3.0-posix
--extra_toolchains @score_gcc_toolchain_15//:x86_64-linux-gcc_15.3.0
```

For another GCC version, use the matching platform and toolchain labels
generated for that version.

## Enable a warning level by default

To enable a warning level whenever Bazel selects this toolchain, add its label
to both `extra_known_features` and `extra_enabled_features` in the
`gcc.toolchain()` declaration. The first attribute registers the feature; the
second enables it by default. For example, add the following attribute to the
registration example above to enable strict warnings by default:

```starlark
extra_enabled_features = [
    "@score_cpp_policies//warnings/gcc/features:strict_warnings",
],
```

You can add `warnings_as_errors` to the same list to make enabled warnings fail
the build. Because warning levels imply the preceding levels, enabling
`strict_warnings` also enables `minimal_warnings`.

## Enable a warning level for one invocation

Enable a warning level for a Bazel build or test by passing its feature name
with `--features`, along with the toolchain settings from the previous section.
This enables the feature for that invocation rather than by default in
`MODULE.bazel`. Each level includes the preceding level:

- `minimal_warnings` enables the minimal warning set.
- `strict_warnings` enables the strict set and implies `minimal_warnings`.
- `all_wall_warnings` enables the broadest set and implies
  `strict_warnings` and `minimal_warnings`.

For example, enable strict warnings for all targets:

```bash
bazel build \
  --host_platform @score_bazel_platforms//:x86_64-linux-gcc_15.3.0-posix \
  --extra_toolchains @score_gcc_toolchain_15//:x86_64-linux-gcc_15.3.0 \
  --features=strict_warnings \
  //...
```

Use `minimal_warnings` or `all_wall_warnings` instead when you want a
different level.

Bazel applies the selected features to C and C++ compile actions. The policy
selects different warning arguments for Linux and QNX.

## Treat warnings as errors

`warnings_as_errors` is independent of the warning levels. Combine it with a
level when you want warnings from that level to fail the build:

```bash
bazel build \
  --host_platform @score_bazel_platforms//:x86_64-linux-gcc_15.3.0-posix \
  --extra_toolchains @score_gcc_toolchain_15//:x86_64-linux-gcc_15.3.0 \
  --features=strict_warnings \
  --features=warnings_as_errors \
  //...
```

Resolve warnings at the selected level before enabling `warnings_as_errors`
across a large codebase.

## Verify the configuration

To run the repository's positive warning test at each level, change to the
`tests/` directory and run these commands:

```bash
bazel test --config=feature_only_gcc_minimal_warnings \
  //:warnings_positive_test
bazel test --config=feature_only_gcc_strict_warnings \
  //:warnings_positive_test
bazel test --config=feature_only_gcc_all_wall_warnings \
  //:warnings_positive_test
```

These test configurations select the GCC 15.3.0 toolchain and enable
`warnings_as_errors`. Each command passes when Bazel reports the test as
passed.

## What's next

Choose a warning level for each build or test invocation. Start with a less
strict level if you need to address existing warnings before raising the
strictness.

# C++ policies for Bazel

`score_cpp_policies` provides reusable C++ build and analysis policies for
Eclipse S-CORE. If you maintain a Bazel C++ workspace, use these policies to
configure GCC warnings, sanitizers, and clang-tidy.

## Get started

The [getting-started guide](docs/getting-started.md) walks through adding the
module to an existing Bzlmod workspace, selecting a GCC toolchain, and
verifying the minimal warning feature. The example targets Linux on x86_64.

To configure a different policy, see:

- [Configure GCC warnings](docs/guides/configure-gcc-warnings.md) for warning
  levels and warnings-as-errors.
- [Configure sanitizers](docs/guides/configure-sanitizers.md) for GCC and
  Clang sanitizer setup. Compiler support varies by sanitizer.
- [clang-tidy integration](clang_tidy/README.md) for the shared check
  configuration and Bazel integration.

Registering a feature makes it available to a toolchain; you must also select
the toolchain and enable the feature for your build or test.

## Contributing

See the [contribution guide](CONTRIBUTION.md) for the contribution process and
project requirements.

## License

This project is available under the [Apache License 2.0](LICENSE). See
[NOTICE](NOTICE) for project notices.

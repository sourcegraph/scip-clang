# scip-clang ChangeLog

## v0.4.4 (beta)

- Rebuild the Docker image with the latest Ubuntu package updates.

[Full release notes](https://github.com/sourcegraph/scip-clang/releases/tag/v0.4.4)

## v0.4.3 (beta)

- Rebuild the Docker image with the latest Ubuntu package updates.

[Full release notes](https://github.com/sourcegraph/scip-clang/releases/tag/v0.4.3)

## v0.4.2 (beta)

- Rebuild the Docker image with the latest Ubuntu package updates.

[Full release notes](https://github.com/sourcegraph/scip-clang/releases/tag/v0.4.2)

## v0.4.1 (beta)

- The Docker image is now based on Ubuntu 24.04 (pinned by digest) and ships
  `ca-certificates` 20260816ubuntu0.24.04.1 or newer, so curl, git, CMake and
  Python in the image no longer trust the compromised eMudhra intermediate CA
  chains. Docker tag pushes now also publish `M.N.P` and `M.N` tags.

## v0.4.0 (beta)

- Updated LLVM to version 21.
  (https://github.com/sourcegraph/scip-clang/pull/513)
- Dropped macOS x86 binaries; only ARM (Apple Silicon) is supported.
  (https://github.com/sourcegraph/scip-clang/pull/515)

## v0.3.3 (beta)

- Fixes missing symbols for template functions using `enable_if`.
  (https://github.com/sourcegraph/scip-clang/pull/506)

## v0.3.2 (beta)

- Common architecture related arguments such as `-march`,
  `-mcpu` and `-mtune` are skipped before pass-through to
  Clang, which should reduce the risk of indexing failures
  when trying to index code meant to be built by `gcc`
  and proprietary compilers which support architectures
  and flag values unsupported by Clang.
  (https://github.com/sourcegraph/scip-clang/pull/488)

## v0.3.1 (beta)

- Fixes an issue where invalid UTF-8 in documentation
  comments could lead to a crash during indexing.
  (https://github.com/sourcegraph/scip-clang/pull/453)

## v0.3.0 (beta)

- Adds initial support for indexing CUDA code, including
  code navigation support for CUDA kernels.
  (https://github.com/sourcegraph/scip-clang/issues/428)

## v0.2.7 (beta)

- Adds a visited set to to avoid performing member lookup in the same
  class repeatedly. Also hard-codes iteration limits to 10k for
  potentially infinite loops to avoid timeouts.
  (https://github.com/sourcegraph/scip-clang/pull/416)

## v0.2.6 (beta)

- The previous release incorrectly changed the log level of
  a 'trace' log line to 'warn'. This release reverts that.

## v0.2.5 (beta)

- Fixes a bug where for in-tree CMake builds (i.e. no `-B` flag),
  with varying `"directory"` keys pointing to project subfolders,
  no SCIP Documents would be emitted in the index (and hence
  precise code navigation wouldn't work).
  (https://github.com/sourcegraph/scip-clang/pull/411)

## v0.2.4 (beta)

- Adds temporary support for better debugging issues
  where seemingly in-project files are treated as out-of-project.
  (https://github.com/sourcegraph/scip-clang/pull/409)

## v0.2.3 (beta)

- Adds support for Find implementations for classes.
  (https://github.com/sourcegraph/scip-clang/pull/393,
  https://github.com/sourcegraph/scip-clang/pull/394,
  https://github.com/sourcegraph/scip-clang/pull/401)
- Adds progress reporting to show information about how many
  translation units have been indexed.
  (https://github.com/sourcegraph/scip-clang/pull/402,
  https://github.com/sourcegraph/scip-clang/pull/405)

## v0.2.2 (beta)

- Fixes a bug where hover docs would be incorrect if a forward
  declaration with some doc comments preceded the actual definition
  in lexical order after pre-processing.
  (https://github.com/sourcegraph/scip-clang/pull/390)
- Adds automatic skipping for compilation database entries which
  do not correspond to translation units, such as those for header files.
  Some compilation database generators like grailbio's generator
  for Bazel can generate compilation databases where over 80% entries
  do not correspond to TUs.
  (https://github.com/sourcegraph/scip-clang/pull/380)

## v0.2.1 (beta)

- Fixes a bug where the base compiler was not located correctly,
  leading to standard library headers not being found.
  This bug is when using a custom LLVM toolchain for Bazel,
  such as grailbio/bazel-toolchain.
  (https://github.com/sourcegraph/scip-clang/pull/375)

## v0.2.0 (beta)

- Adds initial support for **cross-repository code navigation**.
  (https://github.com/sourcegraph/scip-clang/pull/338)
- Landed several performance optimizations around
  skipping occurrence construction (https://github.com/sourcegraph/scip-clang/pull/348)
  and using string interning with a bump allocator.
  (https://github.com/sourcegraph/scip-clang/pull/337,
  https://github.com/sourcegraph/scip-clang/pull/345)
  Depending on proportion of code in a project-external dependency
  vs in-project code, these together **reduce indexing time by 5%-50%**.
- scip-clang now forces indexing of as much code as possible
  in the presence of compiler errors (e.g. due to use
  of unknown AVX or ARM instrinsics). This should improve
  the code navigation experience for large files relying on
  templated hash map/set types that use intrinsics.
  (https://github.com/sourcegraph/scip-clang/pull/356)
- Fixed code navigation for function-local `extern` declarations.
  (https://github.com/sourcegraph/scip-clang/pull/362)
- Added more graceful recovery when semantic analysis is
  not run for some reason, such as when the command-line in
  a compilation database entry is not fully correct.
  For example, the compilation database
  generated by grailbio/bazel-compilation-database
  for Bazel projects may sometimes contain unexpanded Make variables.
  (https://github.com/sourcegraph/scip-clang/pull/368)

## v0.1.3 (beta)

- Fixes a crash when indexing dependent names in templates.
  (https://github.com/sourcegraph/scip-clang/pull/330)

## v0.1.2 (beta)

DO NOT USE

- Improved code navigation for dependent names (types and methods)
  in templates.
  (https://github.com/sourcegraph/scip-clang/pull/317,
   https://github.com/sourcegraph/scip-clang/pull/321)
- Hover docs include doc comments starting with `//` and `/*`
  syntax as well, not just `///` and `/**`.
  (https://github.com/sourcegraph/scip-clang/pull/325)

## v0.1.1 (beta)

- Significantly improved code navigation
  for code using the following language features:
  - `using` declarations
    (https://github.com/sourcegraph/scip-clang/pull/304,
     https://github.com/sourcegraph/scip-clang/pull/305,
     https://github.com/sourcegraph/scip-clang/pull/306)
  - Dependent names (due to use of templates inside templated code)
    (https://github.com/sourcegraph/scip-clang/pull/295,
    https://github.com/sourcegraph/scip-clang/pull/300)
  - Function-local types
    (https://github.com/sourcegraph/scip-clang/pull/292)
  - Method overloads
    (https://github.com/sourcegraph/scip-clang/pull/287)
  - Templated free functions
    (https://github.com/sourcegraph/scip-clang/pull/291)
- Fixed a bug where hover docs from a forward declaration
  would be preferred over the docs on the definition.
  (https://github.com/sourcegraph/scip-clang/pull/298)

## v0.1.0 (beta)

- The Linux release build uses ThinLTO,
  reducing indexing time by about 5%.
  (https://github.com/sourcegraph/scip-clang/pull/281)
- Fixed an issue with undefined behavior in a dependency.
  (https://github.com/sourcegraph/scip-clang/pull/271)
- Fixed an issue with an assertion being hit when emitting
  detailed indexing statistics.
  (https://github.com/sourcegraph/scip-clang/pull/268)

## v0.0.9 (alpha)

- Fixed an issue where indexes over the size of 2GB would cause
  a crash in the driver. The fix has been tested against Chromium,
  where the SCIP index is about 6GB.
  (https://github.com/sourcegraph/scip-clang/pull/256)
- Fixed an issue where the driver would wait for workers to exit
  even if the workers had already exited earlier.
  This removes an NCPU second delay at the end of indexing.
  (https://github.com/sourcegraph/scip-clang/pull/262)
- Added support for tracing using [Perfetto](https://perfetto.dev/).
  (https://github.com/sourcegraph/scip-clang/pull/260,
  https://github.com/sourcegraph/scip-clang/pull/261)

## v0.0.8 (alpha)

- Fixed two issues where relative paths in a compilation database
  lead to standard search directories not being found.
  (https://github.com/sourcegraph/scip-clang/pull/246 ,
  https://github.com/sourcegraph/scip-clang/pull/249)
- Assertion failures inside LLVM in dev builds (`-dev` binaries
  under releases) will now print a stack trace.
  (https://github.com/sourcegraph/scip-clang/pull/244)

## v0.0.7 (alpha)

- Fixed an issue where using-declarations (`using X::Y::Z;`) were
  missing definition and reference information.
  (https://github.com/sourcegraph/scip-clang/pull/240)
- Fixed an issue where references to typedefs and alias declarations
  (`using A = B`) were not emitted correctly.
  (https://github.com/sourcegraph/scip-clang/pull/237)

## v0.0.6 (alpha)

- Added bulk processing for worker results.
  (https://github.com/sourcegraph/scip-clang/pull/222)
- Fixed an incorrect assertion about worker<->job mappings.
  This should prevent a driver crash when many workers run into a timeout.
  (https://github.com/sourcegraph/scip-clang/pull/222)
- The indexing summary printed at the end now includes the number
  of TUs which failed to be indexed.
  (https://github.com/sourcegraph/scip-clang/pull/225)
- Some basic performance optimizations for the core driver loop,
  such as reusing buffers
  (https://github.com/sourcegraph/scip-clang/pull/219)
  and removing wait operations for worker exits out of the core loop.
  (https://github.com/sourcegraph/scip-clang/pull/218)

## v0.0.5 (alpha)

- Fixed spurious error messages showing up during shutdown,
  where worker and driver both wait for each other.
  (https://github.com/sourcegraph/scip-clang/pull/214)
- We now check that the `"file"` keys in a compilation database
  reference files that actually exist on disk, before starting indexing.
  This prevents an assertion from being triggered due to indexing failure.
  (https://github.com/sourcegraph/scip-clang/pull/209)

## v0.0.4 (alpha)

- Improved handling and docs for IPC-related errors, such as when
  the amount of space available is limited (common in Docker),
  as well as when a message size exceeds the IPC buffer size.
  (https://github.com/sourcegraph/scip-clang/pull/187)
- Improved error messages when certain assertions are hit in practice.
  (https://github.com/sourcegraph/scip-clang/pull/196,
  https://github.com/sourcegraph/scip-clang/pull/200,
  https://github.com/sourcegraph/scip-clang/pull/205)
- LLVM assertions are turned off in release builds.
  scip-ruby's own `ENFORCE` checks are still enabled for debuggability.
  (https://github.com/sourcegraph/scip-clang/pull/203)

## v0.0.3 (alpha)

- Added documentation with adoption tips, including how to
  troubleshoot common errors.
  (https://github.com/sourcegraph/scip-clang/pull/186)
- JobIDs printed when running `scip-clang` with `--log-level=debug`
  are now more informative.
  (https://github.com/sourcegraph/scip-clang/pull/189)
- (Dev builds) Added workaround for ENFORCE being hit on encountering
  previously unseen files during index merging.
  (https://github.com/sourcegraph/scip-clang/pull/194)
- (Dev builds) Fixed an ENFORCE being hit around pre-processor handling.
  (https://github.com/sourcegraph/scip-clang/issues/156)

## v0.0.2 (alpha)

- Adds support for automatically inferring correct include
  directories for gcc/g++. This means that the indexer will
  correctly find standard library headers even when a
  `compile_commands.json` file refers to gcc/g++ instead of clang.
  (https://github.com/sourcegraph/scip-clang/pull/178)

## v0.0.1 (alpha)

- Symbols without hover docs will explicitly show "No documentation available".
  (https://github.com/sourcegraph/scip-clang/pull/173)
- Published binaries should work on Debian Buster and Ubuntu 18.04,
  instead of requiring Debian Bullseye / Ubuntu 20.04 or newer.
  (https://github.com/sourcegraph/scip-clang/pull/174)

## v0.0.0 (alpha)

- Initial release with code nav support for various
  language features like macros, #include pragmas, types,
  functions, methods, local variables etc.

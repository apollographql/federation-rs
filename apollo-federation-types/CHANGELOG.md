# Changelog

Not every version is listed here because versions before 0.14.0 did not have a changelog.

## 0.17.12

- Update `apollo-federation` dependency to v2.16.7 (from v2.16.6)

## 0.17.11

- Update `apollo-federation` dependency to v2.16.6 (from v2.16.5)

## 0.17.10

- Update `apollo-federation` dependency to v2.16.5 (from v2.16.4)

## 0.17.9

- Update `apollo-federation` dependency to v2.16.4 (from v2.16.2)
- Update `apollo-compiler` dependency to v1.33.0 (from v1.32.0)

## 0.17.8

- Update `apollo-federation` dependency to v2.16.2 (from v2.16.1)

## 0.17.6

- Update `apollo-federation` dependency to v2.16.0 (from v2.15.0)

## 0.17.5

- Update `apollo-federation` dependency to v2.15.0 (from v2.14.0)

## 0.17.4

- Accept exact `RouterVersion` pins for any major version. `RouterVersion::from_str` previously rejected non-1.x exact pins. Fixes [apollographql/rover#3356](https://github.com/apollographql/rover/issues/3356).

## 0.17.3

- Switch to accessor `code()` method when extracting hint codes from `native::CompositionHint`
- Update `apollo-federation` dependency to v2.14.0 (from v2.13.1)

## 0.17.1

- Update `apollo-federation` dependency to v2.13.1 (from v2.12.0)

## 0.17.1

- Update `apollo-federation` dependency to v2.12.0 (from v2.11.0)

## 0.17.0

- Update `apollo-federation` dependency to v2.11.0 (from v2.8.2)
- Derive `Eq` for `Issue` and `CompositionHint`

## 0.16.1

- Update `apollo-federation` dependency to v2.8.2 (from v2.8.0)

## 0.16.0

- Update `apollo-federation` dependency to v2.8.0 (from v2.7.0)

## 0.15.10

### Features

- Update `apollo-federation` dependency crate to v2.7.0 (from v2.7.0)
- Update `apollo-compiler` dependency crate to v1.30.0 (from v1.28.0)

## 0.15.9

### Features

- Update `apollo-federation` dependency crate to v2.5.0 (from v2.4.0)

## 0.15.8

### Features

- Update `schemars` dependency crate to v1 (from v0.8.21)

## 0.15.7

### Features

- Update `apollo-federation` dependency crate to v2.4.0 (from v2.3.0)

## 0.15.5

### Features

- Derive Hash for `Issue` and `CompositionHint`

## 0.15.4

### Features

- Experimental support for incremental composition steps

## 0.15.3

### Features

- In `RouterVersion`, rename `Latest` to `LastestOne` and add `LatestTwo`

## 0.15.2

### Features

- Prepend `[subgraph_name]` to Issue messages for better error attribution.

## 0.15.1

### Features

- Added new `composition` module behind the `composition` Cargo feature for types related to composition (previously in the `apollo-composition` crate).

## 0.15.0

### Breaking changes

- `GraphQLError.nodes` is now an `Option<Vec<SubgraphASTNode>>`
- All usages of `camino::Utf8PathBuf` have been replaced with `std::path::PathBuf`

### Features

- A new `json_schema` feature derives the `schemars::JsonSchema` trait on `SupergraphConfig` and its sub-types.

## 0.14.1 - 2024-09-19

### Features

- `impl FromIterator<(String, SubgraphConfig)> for SupergraphConfig`

## 0.14.0 - 2024-09-11

### Breaking changes

- Removed `BuildErrorNode` in favor of `BuildMessageLocation`.
- Removed `BuildErrorNodeLocationToken`
- `BuildMessagePoint` now uses `usize` instead of `u32`
- The `build` mod has been renamed `rover` to better represent the interface.
- `SubgraphDefinition` is in the new `javascript` mod.
- Removed `SubgraphDefinition::new` which was just a cloning wrapper around `pub` attributes

### Features

- `impl From<BuildMessage> for BuildHint`
- `impl From<BuildMessage> for BuildError`
- `impl From<PluginResult> for BuildResult`
- Added a new `javascript` mod for types matching the `@apollo/composition` JavaScript package.

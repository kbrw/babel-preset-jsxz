# Changelog

All notable changes to this project will be documented in this file.

## [2.0.0] - 2026-12-11

### Changed

- **Breaking**: the preset now needs Babel 7. It takes `@kbrw/babel-plugin-transform-jsxz` 2, the port of
  the plugin to Babel 7, which drops the Babel 6 packages and their advisories (`babel-traverse` 6 has a
  critical one, GHSA-67hx-6x53-jw92). The generated code is unchanged; see the plugin's changelog.

## [1.1.3] - 2023-06-15

### Changed

- Reopened the `babel-plugin-transform-jsxz` version pinned to allow any version that is non-breaking.

## [1.1.0] - 2022-06-23

### Changed

- Bumped `babel-plugin-transform-jsxz` from `1.0.5` to `1.1.0`, this implies a new feature is accessible.

## [1.0.2] - 2021-01-25

---

Changelog format inspired by [keep-a-changelog]

[keep-a-changelog]: https://github.com/olivierlacan/keep-a-changelog
[unreleased]: https://github.com/kbrw/babel-preset-jsxz/compare/v2.0.0...HEAD
[2.0.0]: https://github.com/kbrw/babel-preset-jsxz/compare/v1.1.3...v2.0.0
[1.1.3]: https://github.com/kbrw/babel-preset-jsxz/compare/v1.1.2...v1.1.3
[1.1.1]: https://github.com/kbrw/babel-preset-jsxz/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/kbrw/babel-preset-jsxz/compare/v1.0.2...v1.1.0
[1.0.2]: https://github.com/kbrw/babel-preset-jsxz/compare/v0.0.0...v1.0.2

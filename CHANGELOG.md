# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this project adheres
to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

> [!NOTE]
> Published as `@grafctory/trio` from version 0.3.1; earlier versions were published as `@metreeca/trio`.

## [Unreleased](https://github.com/grafctory/trio/compare/v0.5.0...HEAD)

### Changed

- Every package declares npm 11.5.1 or later in `engines`, next to Node.js 22.22.0, matching the npm release the
  packages are built and published with

## [0.5.0](https://github.com/grafctory/trio/compare/v0.4.0...v0.5.0) - 2026-12-17

### Changed

- **Breaking**: Upgrade `@grafctory/core` to `^0.16.0`; projects using Core alongside this package raise their own
  `@grafctory/core` dependency to `^0.16.0` as well, so that both packages share a single copy of Core

## [0.4.0](https://github.com/grafctory/trio/compare/v0.3.2...v0.4.0) - 2026-12-04

### Changed

- **Breaking**: Upgrade `@grafctory/core` to `^0.15.0`; projects using Core alongside this package raise their own
  `@grafctory/core` dependency to `^0.15.0` as well, so that both packages share a single copy of Core

## [0.3.2](https://github.com/grafctory/trio/compare/v0.3.1...v0.3.2) - 2026-11-26

### Changed

- README introduces the package as part of the Grafctory framework, and bug reports by email go to `info@grafctory.dev`

## [0.3.1](https://github.com/grafctory/trio/compare/v0.3.0...v0.3.1) - 2026-11-24

### Changed

- Maintenance release with no change to the published API or behaviour

## [0.3.0](https://github.com/grafctory/trio/compare/v0.2.0...v0.3.0) - 2026-11-17

### Changed

- **Breaking**: Upgrade `@metreeca/core` to `^0.14.0`; projects using Core alongside this package raise their own
  `@metreeca/core` dependency to `^0.14.0` as well, so that both packages share a single copy of Core

## [0.2.0](https://github.com/grafctory/trio/compare/v0.1.3...v0.2.0) - 2026-10-19

### Added

- `owl` and `shacl` vocabulary namespaces, covering the complete OWL 2 vocabulary and the SHACL vocabulary with its
  SPARQL, Advanced Features and JavaScript extensions
- `Subject`, `Predicate` and `Object` types for the terms admitted in each `Triple` position, used by `triple` and by
  the `@metreeca/trio/builder` combinators in place of the inline `Blank | Named` unions

### Changed

- Upgrade `@metreeca/core` to `^0.13.0`

## [0.1.3](https://github.com/grafctory/trio/compare/v0.1.2...v0.1.3) - 2026-10-14

### Changed

- Upgrade `@metreeca/core` to `^0.12.1`
- Published exports declare the `@metreeca/source` condition, resolving each entry point to its TypeScript source in
  checkouts linked for local development, while registry consumers keep resolving to the compiled `dist` modules

## [0.1.2](https://github.com/grafctory/trio/compare/v0.1.1...v0.1.2) - 2026-10-01

### Changed

- Realign to the renamed `@metreeca/core` values module, raising the minimum supported version to `0.12.0`: `immutable`
  is imported from `@metreeca/core/values` in place of `@metreeca/core/structures`
- Raise the minimum supported Node.js version to `22.22.0`

## [0.1.1](https://github.com/grafctory/trio/releases/tag/v0.1.1) - 2026-09-09

### Added

- `@metreeca/trio` RDF data model, exposing the `Graph`, `Triple`, `Term`, `Blank`, `Named`, `Tagged` and `Typed`
  types, the `graph`, `triple`, `blank`, `named`, `tagged` and `typed` factories, the `lexical` and `skolemize`
  utilities, and the `rdf` and `rdfs` vocabulary namespaces
- `@metreeca/trio/builder` module of declarative combinators for assembling RDF graphs from domain objects, exposing
  the `Mapper` type, the `resource`, `description` and `property` combinators, and the `link`, `data`, `text` and
  `term` encoders
- `@metreeca/trio/ntriples` module codec for the N-Triples serialisation, exposing the `NTriples` media type and the
  `decodeNTriples` and `encodeNTriples` functions

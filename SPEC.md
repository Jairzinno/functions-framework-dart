# Spec: Package Dependency Updates

## Objective
Update the dependencies of all packages in the `functions-framework-dart` repository to their latest compatible/resolvable versions and resolve any issues arising from the upgrade.

## Tech Stack
- Lang: Dart (SDK ^3.9.0)
- Frameworks: Dart Functions Framework (`functions_framework`), shelf, args, collection, http, http_parser, io, json_annotation, meta, stack_trace.
- Tools: Melos (for multi-package workspace orchestration).

## Commands
- Resolve dependencies: `dart pub get` (at root workspace)
- Run code generator: `dart run build_runner build --delete-conflicting-outputs`
- Check analysis: `dart analyze`
- Run framework tests: `dart test` (inside `functions_framework`)
- Run builder tests: `dart test` (inside `functions_framework_builder`)
- Run integration tests: `dart test` (inside `integration_test`)

## Project Structure
- `pubspec.yaml` - Root workspace configuration.
- `functions_framework/` - Core library.
- `functions_framework_builder/` - Code generation package.
- `integration_test/` - Integration tests.
- `examples/` - Example projects showcasing functions framework.

## Code Style
- We follow standard Dart lint rules defined by `dart_flutter_team_lints`.
- No abbreviations.
- Classes in separate files.
- Newspaper code structure.

## Testing Strategy
- Frame unit tests using `package:test`.
- Run skipped tests (such as build cleanliness verifications) via `--run-skipped`.
- Ensure 100% test pass rate post-dependency updates.

## Boundaries
- **Always do**: Run `dart analyze` and `dart test` before finalizing implementation. Keep SDK constraints consistent.
- **Ask first**: If a major dependency version upgrade requires substantial code refactoring or breaking public API changes.
- **Never do**: Upgrade SDK constraint beyond Dart 3.x range unless explicitly requested.

## Success Criteria
- [ ] All packages resolve their updated dependencies successfully.
- [ ] `dart analyze` returns clean status (zero errors or warnings).
- [ ] 100% pass rate on all unit, builder, and integration tests.
- [ ] Project `README.md` is updated.

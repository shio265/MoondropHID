# Contributing

Contributions to the SDK are welcome. For substantial changes,
open an issue first to discuss the device, protocol, or API change.

## Development setup

The project uses Bun 1.4.3 or later.

```sh
bun install --frozen-lockfile
bun run check
```

`bun run check` builds the package, runs the test suite, and checks the public
TypeScript declarations. To verify the package contents before opening a PR:

```sh
bun pm pack --dry-run
```

## Changes and tests

- Keep changes focused and follow the existing JavaScript and TypeScript
  conventions.
- Add or update focused tests for behavior changes. Place tests alongside the
  relevant area under `tests/` (`hid`, `protocols`, `sdk`, or `package`).
- Reuse helpers from `tests/helpers/` for HID mocks rather than requiring a
  physical device in automated tests.
- For protocol changes, include the device model and protocol affected. Test
  with real hardware when available, and distinguish verified behavior from
  assumptions in the PR description.
- Update the README when supported devices, protocols, or public APIs change.
- Do not include credentials, personal data, or unredacted device logs in a
  commit or public issue.

## Pull requests

Before submitting a pull request:

1. Run `bun run check`.
2. Run `bun pm pack --dry-run`.
3. Describe the change, affected devices, and test coverage. Mention any
   hardware testing and its result.

CI runs on pushes and pull requests. A change is ready to merge when its checks
pass and any device or protocol limitations are documented.

## Security reports

Do not report suspected vulnerabilities in public issues or pull requests.
Follow the private reporting instructions in [SECURITY.md](./SECURITY.md).

## License

By submitting a contribution, you agree it may be distributed under the terms
of [LICENSE.md](./LICENSE.md).

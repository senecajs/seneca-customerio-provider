# Changes

## 1.0.0 2026-11-21

First entry of this change log. Earlier versions are on npm and in the git
history.

* Seneca 4: the peer dependency is `seneca` `^4.0.0` (was `>=3`). Seneca 3
  users stay on `@seneca/customerio-provider@0.2`.
* The entity peer is `@seneca/entity` `^29.0.0` instead of `seneca-entity`.
  The other peers are `@seneca/provider` `^5.0.0` and `@seneca/env` `^0.6.0`,
  which is now optional: the plugin itself does not use it.
* The `seneca-promisify` peer dependency is removed. Seneca 4 has promises
  built in; do not call `use('promisify')` (D4).
* Node.js 24 or later (`engines.node` `>=24`, was `>=14`).
* `customerio-node` is `^5.5.0`. The open range `>=4` already installed 5.x
  for new installs, while the tests ran on 4.x; they now run on 5.x.
* Tests load plugins by full name (`@seneca/entity`, `@seneca/env`,
  `@seneca/provider`). Without credentials they run against a local mock of
  the Customer.io Track API, with dummy `CUSTOMERIO_SITEID` and
  `CUSTOMERIO_APIKEY` values; with credentials (`test/local-env.js` or those
  environment variables) they call the live API. A test for the event entity
  (track) is added. Live calls were not tested on Seneca 4.
* devDependencies: `seneca` `^4.0.0`, `@seneca/entity` `^29.0.0`,
  `@seneca/env` `^0.6.0`, `@seneca/provider` `^5.0.0`, `seneca-msg-test`
  `^5.0.0` and `@types/node` `^24`; `seneca-entity`, `seneca-promisify`,
  `@seneca/doc` (with the disabled `doc` script) and the duplicate
  `customerio-node` entry are removed.
* README: Seneca 4 install line, and a usage example for this provider's
  person and event entities.
* `repository.url` uses `git+https`, `publishConfig` sets public access, and
  the package includes `CHANGES.md`.
* Tests run on the Node.js test runner (`node:test`) with
  `node:assert/strict` instead of jest 29. The tests stay in TypeScript:
  `npm test` compiles them with `src/` into `dist-test/` (`tsc -p test`,
  ignored by git) and runs them. The 4 tests are the same. `toMatchObject`
  is `partialDeepStrictEqual`, `toBeDefined` is `notEqual` to `undefined`,
  and `toContainEqual` checks that a recorded call is deeply and strictly
  equal to the expected one. The compile also writes `package.json` to
  `dist-test/`, since the plugin reads its version from `../package.json`.
  `npm test` prints a coverage report of `src/`, as jest did, with no
  threshold. `test-nocov` runs the tests without it. jest, `@types/jest`,
  es-jest, esbuild, `jest.config.js` and the `test-watch` script are
  removed. The repository has an `.nvmrc` that selects Node.js 24.

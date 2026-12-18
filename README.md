# build-tester

Runs by hand only (Actions tab, Run workflow, or the API's `workflow_dispatch`). Everything private comes from
secrets, so nothing private is stored in this repository or printed in its logs.

- **Day Teet Hui deploy** builds a private site and uploads it to Cloudflare Pages.
- **App build** builds a private app's Windows installer and publishes it straight to that private repository's
  releases (a test prerelease when the tests are red). Nothing built is uploaded here; logs go up only encrypted.
- **Gay Hay build** builds one runner (Vodka, Vodka-RDNA) from its public source, encrypts the zip with `BUILD_KEY`
  and publishes it as a hidden draft of the private repository. Only the app holding the same key installs it.
- **Tests** runs the typecheck and tests of a private source. The log shows only the counts; the full report is
  uploaded encrypted with `BUILD_KEY`.

Secrets: `ORG_TOKEN`, `DAY_TEET_HUI_SOURCE` (or `PRIVATE_REPO`), `DAY_TEET_HUI`, `BUILD_KEY`.

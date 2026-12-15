# Verifying the packaged code

The plugin ships the Node server and the single-file MCP App so that the first
run needs no package installation or downloader. Inspect the original
[server](https://github.com/ltsg123/open-design/tree/14bdbf45ba59ad15ff229645a11746a14d72e154/server)
and [editor](https://github.com/ltsg123/open-design/tree/14bdbf45ba59ad15ff229645a11746a14d72e154/src)
at release 1.3.13. The release's
[marketplace snapshot](https://github.com/ltsg123/open-design/tree/5c9bc85d61a1493c0fc89ff9820206f7c99421f9/plugins/design-canvas)
uses the name design-canvas. For Community Plugins, the package has a new
catalog identity, listing metadata, documentation and MCP configuration
with the release check disabled. The original skill, launchers, icon, bundled
code, license and notices are unchanged. See [SHA256SUMS](SHA256SUMS).

## Optional independent rebuild

Use a clean directory with Git, Bash, Node 24.14.0 and npm 11.9.0 (reference
build on macOS arm64). Review the source and lockfile before running build
scripts. This developer step downloads the public source and npm dependencies.
Run the following from the community repository root.

```sh
set -eu
receipts="$PWD/plugins/open-design/SHA256SUMS"
dest="$(mktemp -d)"
git clone https://github.com/ltsg123/open-design.git "$dest/source"
(
  cd "$dest/source"
  git checkout --detach 14bdbf45ba59ad15ff229645a11746a14d72e154
  echo 'e7a65e82519cf7b6f96a96536fb8837c5617535710da01c21c3d55baa865217a  package-lock.json' | shasum -a 256 -c -
  npm ci --ignore-scripts --no-audit --no-fund
  npm run package:marketplace
  cd dist-release/marketplace/plugins/design-canvas
  shasum -a 256 -c "$receipts"
)
```

The local suite verifies packaged files against these receipts without
network access. It does not rebuild the external project or install Chrome.
For browser tests run `npm test` in the source checkout with Chrome or
Chromium installed. Keep the downloaded checkout only as long as needed.

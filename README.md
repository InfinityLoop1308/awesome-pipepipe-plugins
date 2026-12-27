# Awesome PipePipe Plugins

A community-curated list of third-party plugins for [PipePipe](https://github.com/InfinityLoop1308/PipePipe), plus a ready-to-use plugin repository (`index.json`).

> Plugins run code inside the app and are not reviewed by any app store. Only install plugins from authors you trust. Entries here are listed by the community and are not audited by the PipePipe maintainers.

## Use it in PipePipe

1. Open **Settings → Plugins** and enable plugins.
2. Tap **Add awesome-pipepipe-plugins repository** (shown while this repository is not added yet).
   Or add the URL manually with **Add repository**:

   ```
   https://raw.githubusercontent.com/InfinityLoop1308/awesome-pipepipe-plugins/main/index.json
   ```
3. Pick a plugin from the **Available** list and install it.
4. Restart PipePipe to activate it.

## Plugins

| Plugin | Description | Author | Source |
| ------ | ----------- | ------ | ------ |
| Twitch | Provides access to Twitch, the well-known streaming service | Jonas Mohr | https://github.com/MohrJonas/TwitchPipePipePlugin |
| PMVHaven (NSFW, 18+) | Browse, search and play videos from PMVHaven | mukunaa | https://github.com/mukunaa/NSFW-PipePipe-Plugins-Source |
| PornHub (NSFW, 18+) | Browse, search and play videos from PornHub | mukunaa | https://github.com/mukunaa/NSFW-PipePipe-Plugins-Source |
| Tiny Tiny RSS | Unread YouTube videos from Tiny Tiny RSS as subscriptions | P6g9YHK6 | https://github.com/P6g9YHK6/pipepipe-ttrss |

The official plugins live in a separate, built-in repository and do not need to be added.

## Submit your plugin

New to plugin development? Start with the [PipePipe plugin guide](https://priveetee.github.io/Docs-PipePipe/plugin-guide/) and the [plugin template](https://github.com/InfinityLoop1308/PipePipePluginTemplate).

1. [Build, test and sign your plugin](https://priveetee.github.io/Docs-PipePipe/plugin-guide/testing.html).
2. Host the `.ppp` package somewhere stable (for example a GitHub release asset).
3. Open a pull request that:
   - adds an entry to `index.json`
   - adds a row to the table above
4. Link the plugin's source code in the PR. Closed-source plugins are not accepted.

The first listing of a plugin is reviewed by a maintainer. After that, update PRs are merged automatically when the [check](.github/workflows/check.yml) passes. The check:

- downloads `package` and checks its sha256, its signature and that its `plugin.json` matches the entry.
- requires the PR to change only `index.json` and `README.md`, with a higher `versionCode`.

PRs that add a plugin, change `source` or `publicKey`, remove a plugin or touch anything outside the plugin entries get the `needs review` label and wait for a maintainer, as do PRs whose check fails.

### Index entry format

```json
{
  "pluginId": "org.example.myservice",
  "name": "MyService",
  "versionCode": 3,
  "versionName": "1.2.0",
  "apiVersion": "1.0",
  "author": "Jane Doe",
  "package": "https://example.com/myservice-3.ppp",
  "sha256": "<hex sha256 of the package>",
  "signature": "<base64 Ed25519 signature of the raw sha256 digest>",
  "publicKey": "<base64 raw Ed25519 public key>",
  "description": "Short description",
  "nsfw": false,
  "source": "https://github.com/jane/myservice"
}
```

`description` and `nsfw` are optional. `source` must be a public GitHub repository. PipePipe pins the public key on first install and refuses updates signed with another key.

### Rules

- The plugin must do what its description says and must not collect data without disclosure.
- No malware, ads injection or tracking.
- Keep `versionCode` increasing with every release.
- Entries may be removed if the plugin is abandoned, broken or found to be harmful.
- Harmful plugins are added to `revoked` in `index.json` (`pluginId`, optional `maxVersionCode` and `reason`). PipePipe checks it on start and stops loading matching installed versions from the next start.

## License

The list and index are released under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). Each plugin keeps its own license.

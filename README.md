# Trunk Recorder Pro plugins

The plugins that [Trunk Recorder Pro](https://github.com/TrunkRecorder/trunk-recorder-pro)'s
plugin store offers. Each one has an entry here that pins one release of it:
its version, the commit it was built from, and the SHA-256 of the download
for each platform. The recorder installs only files that match. A maintainer
reviews a plugin when it's added; its later releases are checked and published
by themselves ([Updates](#updates)).

| Plugin | | |
|---|---|---|
| [OpenMHz](https://github.com/TrunkRecorder/trunk-plugin-openmhz) | official | Uploads recorded calls to OpenMHz |
| [Broadcastify Calls](https://github.com/TrunkRecorder/trunk-plugin-broadcastify) | official | Uploads recorded calls to Broadcastify Calls |
| [Rdio Scanner](https://github.com/TrunkRecorder/trunk-plugin-rdioscanner) | official | Uploads recorded calls to an Rdio Scanner server |
| [simplestream](https://github.com/TrunkRecorder/trunk-plugin-simplestream) | official | Streams the audio of calls as they're recorded, over UDP or TCP |
| [Upload script](https://github.com/TrunkRecorder/trunk-plugin-upload-script) | official | Runs a script of yours on each recorded call, as Trunk Recorder's uploadScript does |
| [MQTT](https://github.com/TrunkRecorder/trunk-plugin-mqtt) | official | Publishes calls, unit activity and system status to an MQTT broker, in the format of Trunk Recorder's MQTT Status plugin |
| [Notifications](https://github.com/TrunkRecorder/trunk-plugin-notify) | official | Sends a notification when it hears a signal or tone, an emergency, or a new talkgroup or radio: to Discord, Slack, ntfy, a webhook or a command |
| [Pager](https://github.com/TrunkRecorder/trunk-plugin-pager) | official | Decodes POCSAG and FLEX pages from paging channels and keeps them with their calls |
| [ACARS](https://github.com/TrunkRecorder/trunk-plugin-acars) | official | Decodes ACARS messages from airband channels and keeps them with their calls |
| [Transcribe](https://github.com/TrunkRecorder/trunk-plugin-transcribe) | official | Transcribes recorded calls with a hosted speech-to-text service, and keeps the text with them |
| [Radio2Text](https://github.com/TrunkRecorder/trunk-plugin-radio2text) | official | Sends a varied sample of your calls to Radio2Text, an open speech-to-text dataset for public safety radio |

To write a plugin, start from the
[plugin template](https://github.com/TrunkRecorder/trunk-plugin-template), and read
[Writing plugins](https://github.com/TrunkRecorder/trunk-recorder-pro/blob/main/docs/plugins/writing-plugins.md).

## Listing your plugin

1. Release it with the template's release workflow. That workflow names the
   files, writes `SHA256SUMS` and attests each file's build provenance, and
   the registry needs all three. See
   [Releasing](https://github.com/TrunkRecorder/trunk-recorder-pro/blob/main/docs/plugins/writing-plugins.md#releasing).
2. Fork this repository and add your entry:

   ```sh
   ./add-release https://github.com/you/trunk-plugin-pager v0.1.0
   ./check plugins/pager.json
   ```

   `add-release` writes `plugins/<id>.json` from the release, adds your
   repository to `approved.json` and rebuilds `index.json`. `check` downloads every file and checks it (below). It needs
   Python 3.9 or later and the [GitHub CLI](https://cli.github.com) (`gh`).
3. Open a pull request with what it wrote: your entry, `index.json` and
   `approved.json`. A maintainer reviews it.

## Updates

**Release an update and you're done**: no pull request. Once an hour, the
[Updates](.github/workflows/updates.yml) workflow looks at each listed repository's releases, runs
the checks below on a later version, and commits its entry. It takes full releases made with the
template's release workflow, not prereleases.

- **An official plugin's** release is published in the next run.
- **A community plugin's** waits 24 hours first, so that there's time to stop a bad one. Replacing a
  release's files starts its wait again; releasing another version doesn't. To withdraw a release
  that's waiting, delete it or mark it a prerelease.
- **A maintainer looks first** when its name or license changes, when the repository has changed hands or isn't the one
  that was approved, and when a check fails.

A release that waits or needs a maintainer has an issue here, which closes by itself.

### For maintainers

`approved.json` says which repositories are approved, by GitHub's numbers for the repository and its
owner. `add-release` adds a new plugin's.

- **Publish one now:** run the Updates workflow with its id and version. It neither waits nor is
  held, but it's still checked. (A repository that changed hands needs a pull request: delete
  `plugins/<id>.json`, then `add-release` approves it again, where it is now.)
- **Stop a version:** `"blocked": ["1.2.3"]` under its id in `approved.json`. If it's published
  already, put its entry back in the same commit (the file from before, then
  `tools/registry.py build-index`). Recorders that installed it keep it.
- **Publish each of its updates by hand:** `"updates": "manual"` under its id.
- **Stop all of it:** set the repository variable `PUBLISH_UPDATES` to anything but `true`. Each run is
  then a dry run, and its summary says what it would do.

## An entry

```json
{
  "id": "openmhz",
  "name": "OpenMHz",
  "description": "Uploads recorded calls to OpenMHz.",
  "repository": "https://github.com/TrunkRecorder/trunk-plugin-openmhz",
  "homepage": "https://openmhz.com",
  "license": "GPL-3.0-or-later",
  "tier": "official",
  "version": "0.1.1",
  "api": 1,
  "tag": "v0.1.1",
  "commit": "669ea2d10b193728b82276ec9ed77c81118f164f",
  "assets": {
    "x86_64-unknown-linux-gnu": {
      "url": "https://github.com/TrunkRecorder/trunk-plugin-openmhz/releases/download/v0.1.1/openmhz-0.1.1-x86_64-unknown-linux-gnu.tar.gz",
      "sha256": "74c54539…"
    },
    "aarch64-unknown-linux-gnu": { "url": "…", "sha256": "…" },
    "universal-apple-darwin": { "url": "…", "sha256": "…" },
    "x86_64-pc-windows-msvc": { "url": "…", "sha256": "…" }
  }
}
```

- `name`, `description`, `homepage`, `license` and `api` are what the
  plugin's `--describe` says. `homepage` is optional. `api` is 1, or 2 for a
  plugin built on SDK 0.24.0 or later: a recorder older than plugin copies
  shows that one as needing a newer Trunk Recorder Pro and won't install it.
- `tier` is `official` for plugins maintained with the recorder, in the
  TrunkRecorder organization, and `community` for everyone else's. The store
  shows which is which.
- `tag` is `v<version>`, and `commit` is the commit it pointed at when the
  entry was written. Tags can be moved; the commit says which source it is.
- `assets` has one download for each platform the plugin is built for.
  `x86_64-unknown-linux-gnu` is required, because CI runs that build.

`index.json` holds every entry in one file, which is what the recorder
fetches. Don't edit it by hand: `add-release` rebuilds it, and so does
`tools/registry.py build-index`.

## What the checks do

On every pull request, for each entry it adds or changes, and on every update before it's published, CI:

- checks the entry's fields, and that every URL is a download from the
  entry's own repository, at its tag
- checks that the repository is the one in `approved.json`
- checks that the tag still points at the entry's commit
- downloads every file and checks its SHA-256
- checks every file's build provenance with `gh attestation verify`: GitHub
  Actions built it in the entry's repository, from the tag, at the commit
- unpacks the Linux build and runs its `--describe`, which must agree with
  the entry on id, name, description, version, `api` and repository

A weekly run checks every entry again, which catches a release deleted or a
tag moved after its entry was merged.

`--describe` runs the plugin's code. It runs on a GitHub-hosted
runner with read-only permissions, and without the workflow's token in its
environment. Updates are committed by another job, which runs none of it.

## Review

The checks prove where the files came from, not that they do no harm. A maintainer reviews the rest
when a plugin is added:

- **The source is public**, and its license allows it to be listed.
- **It does what it says**, and nothing else. In particular, it sends no data
  anywhere the user didn't configure.
- **Secrets are marked** `x-secret` in its settings, and never logged.
- **It copes without M4A**, if it asks for M4A.
- **It starts with its default settings**, or says in its error what to set.
- **The id is fitting** and doesn't impersonate another plugin or service.

For an update that needs a maintainer, review looks at what changed since the commit in the current
entry: `https://github.com/<owner>/<repo>/compare/<old commit>...<new commit>`.

## License

MIT.

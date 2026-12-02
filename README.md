# mobile-ci

CI-only repository. Builds the Utusu mobile apps (Android APK, iOS unsigned
IPA, iOS UI screenshots) from the **private** source repo
[daffaroffi/utusu.my.id](https://github.com/daffaroffi/utusu.my.id) on free
public GitHub-hosted runners (the private repo's Actions quota is exhausted,
and public-repo standard runners are free — macOS included).

**No source code lives here.** The workflows are the only content; they check
out the private repo read-only via a deploy key and ship every build output
back to the private repo as a GitHub Release asset — never as an artifact of
this public repo.

## Workflows

| Workflow | Runner | Trigger | Output |
|---|---|---|---|
| `android-build.yml` | ubuntu-latest | workflow_dispatch | APK + layout snapshots → Release `android-<sha>` (or the given `v*` tag) in the private repo |
| `ios-build.yml` | macos-26-intel | workflow_dispatch | unsigned IPA → Release `ios-build-<NN>` in the private repo |
| `ios-release.yml` | macos-26-intel | workflow_dispatch (`ref` = `v*` tag) | unsigned IPA → Release with that tag in the private repo |
| `ios-uitest.yml` | macos-26-intel | workflow_dispatch | 8 page screenshots → Release `uitest-<sha>` in the private repo |

## Run

```bash
gh workflow run android-build.yml -R daffaroffi/mobile-ci -f ref=master
gh workflow run ios-build.yml    -R daffaroffi/mobile-ci -f ref=master
gh workflow run ios-uitest.yml   -R daffaroffi/mobile-ci -f ref=master
```

`ref` accepts a branch, tag, or commit SHA **in the private repo**.

## Secrets & keys

- `CHECKOUT_KEY` (secret) — **read-only** deploy key of the private repo
  (`mobile-ci-readonly`), used by `actions/checkout` `ssh-key`.
- `DELIVER_KEY` (secret) — **read/write** deploy key of the private repo
  (`mobile-ci-deliver`), used only to push build outputs to the `dist` branch.

## Security model

- Triggers are `workflow_dispatch` only — no `pull_request_target`, and fork
  PRs can never reach the secrets.
- Build logs are reduced to error lines (`xcodebuild -quiet`, filtered
  failure tails) so compile output never prints private source lines.
- No `upload-artifact` on this public repo: artifacts of a public repo are
  downloadable by anyone and would leak the compiled app.
- Deployment keys are scoped to the single private repo; the read-only one
  cannot write, the deliver one is stored only in this repo's secrets.
- Outputs are pushed to the private `dist` branch as opaque versioned files;
  a small `ci-deliver.yml` workflow in the private repo (triggered by that
  push) attaches them to GitHub Releases using its own `GITHUB_TOKEN`.

# lab-bot

This repo stores reusable GitHub Actions workflows that are called by other repositories.

## Workflows

### `.github/workflows/bump-image-ref.yml`

Updates an image reference in a refs file, commits the change to a new branch, and opens a pull request.

Inputs:
- `target_repo` (required): repo to update, in `owner/name` format.
- `image_key` (required): key to update in the refs file.
- `image_ref` (required): new value for the key.
- `image_name` (required): short image name used in branch/PR titles.
- `source_repo` (required): repo that produced the image (for PR body).
- `source_sha` (required): commit SHA that produced the image (for PR body).
- `refs_file` (optional): path to refs file. Default: `deploy/image-refs.env`.
- `base_branch` (optional): PR base branch in `target_repo`. Default: target repo default branch.

Secrets:
- `TARGET_REPO_PAT` (optional): token used to checkout/push/create PR in `target_repo`. Required for cross-repo writes.

Caller requirements:
- The target refs file must exist in `target_repo`.
- If `target_repo` is not the caller repo, pass `secrets.TARGET_REPO_PAT` with repo write access.
- Caller workflow must grant `contents: write` and `pull-requests: write` permissions.

Example:

```yaml
name: Bump image ref

on:
  workflow_dispatch:

permissions:
  contents: write
  pull-requests: write

jobs:
  bump:
    uses: dkingman/lab-bot/.github/workflows/bump-image-ref.yml@main
    with:
      target_repo: dkingman/lab-bot
      image_key: APP_IMAGE
      image_ref: ghcr.io/acme/app@sha256:deadbeef
      image_name: app
      source_repo: acme/app
      source_sha: 0123456789abcdef0123456789abcdef01234567
      refs_file: deploy/image-refs.env
    secrets:
      TARGET_REPO_PAT: ${{ secrets.LAB_BOT_PAT }}
```

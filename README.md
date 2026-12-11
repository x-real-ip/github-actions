# github-actions
Repo to store all my reusable Github action workflows

## Renovate

`renovate-preset.json` is the shared [Renovate](https://docs.renovatebot.com/) config for all my repositories.
Each repository has a `renovate.json` that extends it:

```json
{
  "extends": ["github>x-real-ip/github-actions:renovate-preset"]
}
```

It replaces the old `new-release-issue.yaml` workflow (still available at tag `v3.2` and earlier).

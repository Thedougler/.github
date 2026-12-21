# .github

Default community health files for every repository of this account that has none of its own
([GitHub docs](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file)):
the issue forms and chooser config in `.github/ISSUE_TEMPLATE/`, the pull request template in
`.github/pull_request_template.md` and `CONTRIBUTING.md`. They apply to private repositories too; this repository must
stay public for them to apply. A repository with its own `.github/ISSUE_TEMPLATE/` uses none of the forms here.

The forms set `needs-triage`, the label the software factory's triage reads; a form's label applies only where the
repository has it, which homelab-ops' OpenTofu `github` root ensures on every repository. The pull request template
follows Nick's PR body convention (the `pr` skill) and ends with `Closes #<n>`.

`Thedougler/.github` and `hobvtt/.github` carry the same files, since defaults apply per account: change both together.

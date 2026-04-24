# PR Pinger

PR Pinger is a small VS Code extension for contributors to the
[`microsoft/vscode`](https://github.com/microsoft/vscode) repository. It
watches for recent open VS Code pull requests that appear to need an initial
review and shows one of them in the status bar.

This extension is intentionally narrow: the GitHub repository it queries is
hard-coded to `microsoft/vscode`, and the filtering logic matches conventions
used by the VS Code repository.

## Why Is This Recommended?

The VS Code repository includes `jrieken.vscode-pr-pinger` in its workspace
extension recommendations. When you are developing VS Code, the extension helps
surface pull requests that may otherwise be missed by showing a lightweight
status bar nudge for recent PRs that have not yet received reviews or explicit
review requests.

## What It Does

After VS Code finishes starting up, PR Pinger:

- Uses VS Code's built-in GitHub authentication provider.
- Queries the latest open pull requests in `microsoft/vscode`.
- Filters for recent non-draft PRs from repository members that have no reviews
  and no review requests.
- Ignores PRs authored by the signed-in GitHub account.
- Shows a matching PR in the status bar.
- Opens the PR in your browser when you select the status bar item.
- Rechecks the shown PR periodically and hides the item once the PR no longer
  needs review.

When you return to VS Code after being away for several minutes, PR Pinger may
show a stronger warning-colored status bar item to make the review nudge more
visible.

## Requirements

- VS Code 1.67 or newer.
- A GitHub account that can authenticate through VS Code.
- Access to the `microsoft/vscode` repository's pull requests.

The extension requests the GitHub `repo` scope because it uses GitHub's GraphQL
API through VS Code's GitHub authentication session.

## Settings

PR Pinger contributes one setting:

- `prpinger.presentation`: Controls how the status bar item is labeled.

Accepted values:

- `short`: Shows a shortened form of the PR title with vowels removed. This is
  the default.
- `number`: Shows the PR number.

## Limitations

- PR Pinger is not a general-purpose pull request notification extension.
- It only queries `microsoft/vscode`.
- It does not let you configure additional repositories or review rules.
- It is designed as a contributor workflow helper, not as a replacement for
  GitHub notifications or the GitHub Pull Requests extension.

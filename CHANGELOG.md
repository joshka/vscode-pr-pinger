# Changelog

## Unreleased

- Document PR Pinger for the VS Code Marketplace and Extensions view.

## 0.0.6

- Add configurable status bar label presentation.
- Support showing either the PR number or a shortened title without vowels.

## 0.0.5

- Remove the problem watcher from the extension development task setup.

## 0.0.4

- Switch packaging output from `out` to `dist`.

## 0.0.3

- Move the GitHub GraphQL package to development dependencies because it is
  bundled into the extension.

## 0.0.2

- Provide status bar nudges for recent `microsoft/vscode` pull requests that
  appear to need review.
- Add repository metadata for `jrieken/vscode-pr-pinger`.
- Filter candidate PRs based on the assignee convention used by the VS Code
  repository.

# Contributing

## Rules

<!-- Delete the sentence about an older major version when this repository has no version branch. When this project has a rule about what belongs in it, such as when to add a helper to a library, give that rule a section of its own in this file. Delete this comment. -->

- **Every pull request has a GitHub issue.** Search the existing issues first. When no
  issue exists, open one, and then link it in the pull request with `Fixes #123`. The issue
  is where we agree on the problem before somebody reviews a solution.
- **Create your branch from `main`.** When the problem occurs only in an older major
  version, create the branch from the branch of that version, such as `10.x`, and open the
  pull request against that branch.
- **Keep your pull request small and about one subject.** That makes it easier to review.
- **The title of the pull request is a [conventional commit]**, such as
  `fix(checkout): fix the missing delivery date`. We squash a pull request into one commit.
  The release tooling reads the title to make the release and the changelog.
- **Run the tests before you open the pull request.** A pull request with a failed test is
  not reviewed.
- **Report a security vulnerability in private.** Send an email to security@myparcel.nl, and do
  not open a public issue.
- **Please write in English**, so that everyone can understand it. An issue in Dutch is fine
  too.

## Set up the project

<!-- Prerequisites and install steps for this repository. -->

## Run the tests

```shell
[test command]
```

## Using Claude

`.claude/settings.json` turns on the Claude Code plugin `external-integrations-basekit` for
MyParcel developers. Only they can read the repository that holds it. For everyone else,
Claude Code cannot load the plugin and works without it.

## More documentation

<!-- One line for each page in `docs/`: a link, and when a developer must read it. Delete this section when the repository has no `docs/` folder. -->

- [`docs/[page].md`](docs/[page].md): [when to read it]

[conventional commit]: https://www.conventionalcommits.org/en/v1.0.0/#summary

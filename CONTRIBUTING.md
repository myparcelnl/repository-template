# Contributing

## Rules

- **Every pull request has a GitHub issue.** Search the existing issues first. When no
  issue exists, open one, and then link it in the pull request with `Fixes #123`. The issue
  is where we agree on the problem before somebody reviews a solution.
- **Create your branch from `main`.** When the problem occurs only in an older major
  version, create the branch from the branch of that version, such as `10.x`, and open the
  pull request against that branch.
- **The title of the pull request is a [conventional commit]**, such as
  `fix(checkout): fix the missing delivery date`. We squash a pull request into one commit.
  The release tooling reads the title to make the release and the changelog.
- **Run the tests before you open the pull request.** A pull request with a failed test is
  not reviewed.

## Set up the project

<!-- Prerequisites and install steps for this repository. -->

## Run the tests

```shell
[test command]
```

## More documentation

<!-- One line for each page in `docs/`: a link, and when a developer must read it. Delete this section when the repository has no `docs/` folder. -->

- [`docs/[page].md`](docs/[page].md): [when to read it]

[conventional commit]: https://www.conventionalcommits.org/en/v1.0.0/#summary

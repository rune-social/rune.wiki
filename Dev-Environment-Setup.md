# Background
All commits in Rune's `main` branch must be "working", to a degree where we can run integration tests on it. This allows the use of `bisect` when regressions occur.

## Merge vs. Rebase
The point of using `bisect` is to pinpoint the exact commit that introduced a regression, and to try to understand *why* that change caused the regression. For this purpose, we aim to have linear commit history, where one commit corresponds to single "feature", on the trunk.

To have this linear history in trunk, we strongly encourage the use of rebase instead of merge.

## Squashing commits
In addition to having a linear commit history, all commits in the trunk must have passed all the lint, build, unit and integration tests that existed up to that point. This means that we can't have any *partial* features in trunk. In other words, if you made 3 commits to implement a single feature, those 3 commits *MUST* be squashed into single commit when it lands on the `main` branch.

If you are implementing two distinct features where one depends on another, please create two PRs. Alternatively, you can use Sapling's commit stacks as below:

# Sapling
[Sapling](https://sapling-scm.com/) is a VCS developed by Meta, which is built around the above ideas. It supports Git upstreams natively. While you don't have to use Sapling to contribute to Rune, Sapling brings some quality-of-life improvements when working with repositories following this rebase-first philosophy.

## Setting up Sapling
Follow the [installation guide](https://sapling-scm.com/docs/introduction/installation) and read through its [getting started](https://sapling-scm.com/docs/introduction/getting-started) guide to set up your identity and learn its basic concepts.

There's also a [Git cheat sheet](https://sapling-scm.com/docs/introduction/git-cheat-sheet). Alternatively, you can do `sl git <git_subcommand>` to find a matching sapling subcommand for given git command.

## Helpful commands
- `sl ssl` (***S***uper ***S***mart ***L***og) - show the relevant commits of the tree as a neat graph. (like `git log`)
- `sl status` - like `git status`
- `sl pull` - like `git fetch --all`. Sapling will not touch the current HEAD without `--rebase` flag.
- `sl rebase -s <hash> -d <hash>`. Rebase the source commit (and all its stacked children) to the destination. If `-s` flag is not specified, current checkout is implied.
- `sl goto <hash>` - like `git checkout`
- `sl pr submit --draft` - submit the current commit and all its parents as a [ReviewStack](https://reviewstack.dev/)-stacked PRs. `--draft` marks the PRs as Draft.
- `sl shelve` / `sl unshelve` - like `git stash`. You can name your shelves using the `-n` flag.

## Scenario 1: implementing a feature
1. You add some files and edit some files, partially implementing the feature.
2. Do `sl addremove` to make sapling track the newly added files (you can skip this step if you only modified the files that are already being tracked)
3. Do `sl commit -m <explanation of feature that you are working on>` to make a commit.
> However, you've only partially implemented the feature you've been working on. Remember we CANNOT have any partial commits on the trunk!
4. You implement the rest of the feature. (don't forget to do `sl addremove` again if you added new files!)
> Since we are working on the same feature, instead of creating a new commit, we simply `amend` the new changes to the commit we created in step 3.
5. Do `sl amend`. Logically, you can think of this as "modifying the existing commit to include the new changes". 
    - Technically speaking, this is implemented as creating a new commit and hiding the old commit under the hood. This means that the commit identifier changes when you amend, so you can "undo" the amend by executing `sl goto <hash_before_amend>`.
    - If you're undoing your last command, there's a shortcut: `sl undo`.
> To ensure your change still makes sense to any possible changes in trunk that were made while you've been working on this feature, you want to rebase often as you work.
6. Do `sl pull && sl rebase -d main` to rebase your current changes onto main. You might find the `--interactive` flag for the `rebase` command helpful.
7. Check if your current changeset passes all format / lint / tests locally.
8. Now do `sl pr submit --draft` to submit your PR directly to GitHub!
> If you're following along, try doing `sl ssl` on each step to see what's going on!

## Scenario 2: implementing two distinct features (where one depends on another) at once
> Since the second feature is a "different" feature than the first one, you should make a separate commit, dependent on the first one. We can use Sapling's "commit stack"s to achieve this.
1. For implementing the first feature, just follow the scenario 1 up to step 7.
2. Once you're ready to implement the second feature, make a new commit using `sl commit` *while* the first commit is checked out.
> This will create a stack of commits with a parent-child relationship. Try `sl ssl` to see it visually.
3. Follow steps 4-7 of scenario 1 to finish the second feature.
4. Once you're ready, you can submit both commits at once using `sl pr submit --draft`.
    - Note that your current checkout should be the top of the stack you're submitting.
> This creates a stacked PR. These types of PRs are marked as the message "Stack created with Sapling" on the bottom of their summary. These are best reviewed using the ReviewStack links on them.

---

When using Sapling, it is recommended to `commit` early, `amend` often, and run `pull` and `rebase -d main` after every `amend`. 

# Toolchain installation
1. Install Rust using [rustup](https://rustup.rs/).
2. Enable nightly: `rustup component nightly`

I personally recommend VSCode with [rust-analyzer](https://rust-analyzer.github.io/) plugin, if you don't already have a preferred editor that supports LSP.

# Formatting
We use some unstable features of `rustfmt` for formatting. To format your code, do `cargo +nightly fmt`.
- If you're using VSCode, you might find enabling `format on save` helpful.

# Linting
`Clippy` is an excellent static analysis tool for Rust. Run `cargo clippy` to run it. Note that all enabled clippy lints must pass to land the PR to trunk.

# Building
For debug builds, do `cargo build`. Alternatively, you can run `cargo run` to build and run with single command.

For optimized builds, do `cargo build --release` or `cargo run --release`.

# Running unit tests
Do `cargo test`. If you're using VSCode, the rust-analyzer plugin lets you attach debugger to unit tests directly on the UI.
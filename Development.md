## Organization
* Vision board: strategy, use cases and user stories
* Task board: priorization and tracking work on issues and PRs

## Setup and working in parallel
Workflow is more or less based on https://reflectoring.io/github-fork-and-pull/
See also https://blog.sffc.xyz/post/185195398930/why-you-should-use-git-pull-ff-only

* Create a fork of proFit in your own GitHub user account
* Clone your fork `git clone ...`
* `cd profit`
* `pip install -e .`
* Add upstream master as second remote: `git remote add upstream https://github.com/redmod-team/profit.git`
* Regularily fetch and rebase on changes from upstream: 
  * `git fetch upstream`
  * `git rebase upstream/master`
* Push also writes upstream changes to your fork: `git push --force-with-lease`
* When you want to merge back your changes into upstream, create a pull request on GitHub. From there on, avoid rebasing and force pushes.

## Creating documentation

As many Python packages, we use Sphinx for documentation. Configuration and source files sit in
`doc/`. Running `make html` inside creates output HTML documentation files in `_build`. The official documentation is generated from the github repository and published on https://profit.readthedocs.io
## Setup and working in parallel
Workflow is more or less based on https://reflectoring.io/github-fork-and-pull/
See also https://blog.sffc.xyz/post/185195398930/why-you-should-use-git-pull-ff-only

* Create a fork of proFit in your own GitHub user account
* Clone your fork `git clone ...`
* `cd profit`
* `pip install -e .`
* Add upstream master as second remote: `git remote add upstream https://github.com/redmod-team/profit.git`
* ~Set rebase as default for pulling: `git config pull.rebase true`~
* Regularily pull changes from upstream: `git pull --ff-only upstream master`
* Push also writes upstream changes to your fork: `git push`
* When you want to merge back your changes into upstream, create a pull request on GitHub

## Creating documentation

As many Python packages, we use Sphinx for documentation. Configuration and source files sit in
`doc/`. Running `make html` inside creates output HTML documentation files in `_build`.
We still need to make the generated documentation available on readthedocs.
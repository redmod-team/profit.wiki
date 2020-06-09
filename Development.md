### Setup and working in parallel
Workflow is more or less based on https://reflectoring.io/github-fork-and-pull/

* Create a fork of proFit in your own GitHub user account
* Clone your fork `git clone ...`
* `cd profit`
* `pip install -e .`
* Add upstream master as second remote: `git remote add upstream https://github.com/redmod-team/profit.git`
* Set rebase as default for pulling: `git config pull.rebase true`
* Regularily pull changes from upstream: `git pull upstream master`
* Push also writes upstream changes to your fork: `git push`
* When you want to merge back your changes into upstream, create a pull request on GitHub



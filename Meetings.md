# proFit weekly
Sync with https://pad.gwdg.de/lOiz56TIS4e5E9-92q-2MQ?both#

### 2021-04-02 weekly
* Robert: Slurm & ZeroMQ works
    * Slurm needs some refinement still
    * [ ] Chris: VSC cluster access
* Codes: 
    * [ ] Chris / Michael Eder: GORILLA ?
    * [ ] Chris: Algae
        * Make repo accessible
        * Replace hardcoded stuff by config file 
* Michael: Visualization
    * fit + multiple fits + fit variance in 1D + 2D works now
    * need to get either fit variance sig_fit or full data variance = sig_fit + sig_n. For visualization the latter is better. e.g. `predict_f` versus `predict_y` in gpflow
    * [ ] Maximilian: add option to predict.
    * [ ] show full variance per default
    * [ ] fit as contour plot, data as coloured markers
    * [ ] 3d contour plot / isosurface plot: input as 3d, color as output
* Maximilian: Surrogate classes
    * class structure
    * auto detect which model to load
    * *in progress:* improve active learning
* Discuss:
    * Override config with e.g. `~/.config/profit/defaults.yaml`
    * one config file per *study* directory, template directory external if needed


### 2021-03-25 weekly
* Maximilian: rework of Surrogate structure, PR in a few days
* Discussion about Software Engineering, OOP
* Release planned sometime in april
* Chris: mini-lecture on PCA/SVD
    * https://stats.stackexchange.com/questions/134282/relationship-between-svd-and-pca-how-to-use-svd-to-perform-pca
    * https://scikit-learn.org/stable/modules/generated/sklearn.decomposition.PCA.html
    * Follow-up: https://stats.stackexchange.com/questions/159325/what-fast-algorithms-exist-for-computing-truncated-svd

### 2021-03-19 weekly
* Robert: explain new run flow, idea behind it
* How to use / load fit model
* How to use GORILLA
    * [x] Chris: ask Michael
* Francesco: explain linear regression

### 2021-03-12 weekly

* Michael: update on sliders & filters
* Francesco: will present linear regression next week
* Robert: update on new run flow & config options, PR within the next week
* Maximilian: discuss PR #87, active learning
* Issue / Discussion: record default values (for config options) in a file

### 2021-03-09 Maximilian, Chris
* https://github.com/sods/paramz/blob/897fb8b92f51c17e1dd92c60f69df718a3899d1b/paramz/optimization/optimization.py#L100
1) Find GPy `Optimizer` object
2) Get Hessian from `opt_result` property
3) Profit.

`v_i dK_i/dl_j` is computed in GPy (reverse mode autograd)
`dm/l_i Sig_ij dm/dl_j`

$a = dm/d\boldsymbol{\theta}^T\Sigma dm/d\boldsymbol{\theta}$
$\Sigma = L^T L$
$a = (L\,dm/d\boldsymbol{\theta})^2$

### 2021-03-05 weekly

* Active learning implemented based on variance by Maximilian
    * Compatibility with distributed computing
    * Parallel active learning (e.g. 64 new points): information vs distance
        * TODO Maximilian: Literature research
        * TODO Robert: Look and think about single and multiple points on cluster
* Parallel stuff from Robert on https://github.com/redmod-team/profit/wiki/Dev:-Run-Configurations
* Visualization from Michael: Filtering working, continuing
* Francesco studies linear regression, can also use ChaosPy, goal: added variance
* Misc
    * Mockup example was not working but fixed in Maximilian's branch

* [4 slides on project management (Chris)](https://cloud.tugraz.at/index.php/apps/onlyoffice/s/68E5FA64EGHayc5)

### 2021-03-02 Robert, Chris

* focus on `acluster` (TU Graz, SLURM)
* focus on `mockup` & `GORILLA`
* `profit` should run on the cluster
    * a part of it on the login node, most operations via the job submission
    * a `dash` server (`profit ui`) will run on the login node
      via ssh tunneling the user can access it via the browser
* goal: interactively handling requests (runs, fits, ?)
    * **Question**: how to handle communication?
* `easyVVUQ`: in parts similar, different design choices
* `dask`: overhead, requires server, not really what we need
* `SLURM`: 
    * small jobs can be submitted with little resource usage (e.g. for handling messages)
    * to submit many similar jobs, a `Job Array` should be used
* **Goal:**
    * `profit main` runs on the login node, handles messages
    * computation is done inside jobs (`fit`, `run`)
    * event-driven communication, iteractive (workers tell main that they are done, or that parts are finished)

### 2021-02-26

* GORILLA
* ?

### 2021-02-12

* Go through issues

---

### 2021-02-05 Maximilian, Robert, Michael, Chris

* Git basics
* Pull request Maximilian
* Go through issues ->
* Discussion
  * Template format: curly braces bad for JSON or C? Jinja-style with double brackets better?

* Development Documentation: https://github.com/redmod-team/profit/wiki
* User Documentation: https://profit.readthedocs.io/en/latest/

TODO:
* Michael, Robert: Send github username to Chris

---

### 2021-01-29 Maximilian, Chris

* Presentation progress Maximilian
* Go through issues ->
* Discussion
  * Template format: curly braces bad for JSON or C? Jinja-style with double brackets better? ->
  * How advanced should hyperparameter optimization be? Or even MCMC?
  * Field-valued outputs (e.g. 1000x1000 temperature points)? x,y as more input dimensions?

---

### 2021-01-21 Maximilian, Chris

1. Brainstorming
2. Discuss organization
3. Start priorization of work

#### Open questions

* How to start runs on different backends? (-> Bachelor Thesis?)
    * SLURM, local
    * Reuse Dask, EasyVVUQ?
* Keep YAML or use Python/Jupyter?
    * Users often don't want to write code
    * EasyVVUQ uses Python to configure
    * Best: YAML = OrderedDict = JSON equivalent

#### Unique selling points
What does proFit offer that other tool's don't?

* Active learning
* Get as much as possible from small data
* Clever UQ by GPs
* UI level: as simple and straightforward as possible
* API level: as flexible as possible

Compare in particular to https://github.com/UCL-CCS/EasyVVUQ
* How to integrate?
* EasyVVUQ uses https://dask.org for jobs on cluster
* EasyVVUQ uses chaospy for PCE

#### Backends
Which backends do we support in the future?

GPs:
* GPy
  * Pros: Design, install (2 MB)
  * Cons: Maintenance, docs
* GPyTorch
  * Pros: Algorithm design (iterative CG), RAM, scalability
  * Cons: PyTorch install (500 MB), reliability
* Custom Sympy+Fortran
  * Pros: Flexibility, analytical derivatives, performance, f2py in active development
  * Cons: User-friendliness (Windows+f2py), packaging, non-standard

PCE:
* ChaosPy
  * Pros:
  * Cons:
* Fortran code of Roland Preuss (UQP)
  * Pros:
  * Cons:

#### To Do
* Revise abstract interface for surrogates (test on GPy, custom)
* Test cases: GPy and custom must give the same
* Define configuration options for GP in YAML
* Revise examples

#### Not To Do (now)
* PCE
* Cluster computing
* Dimension reduction

#### Misc

* Add points by Morrison-Woodbury formula (at fixed hyperparms)
* https://github.com/itpplasma/NEO-RT -> next time
* Issues, planning, code reviews, tests -> next time



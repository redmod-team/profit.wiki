# proFit weekly
Sync with https://github.com/redmod-team/profit/wiki/Meetings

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



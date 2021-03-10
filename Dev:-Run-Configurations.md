# Proposals for different run configurations
**None of the following features have been implemented yet!** [Mar 2021]

## Options
| option      | type                | default | description
| ----------- | ------------------- | ------- | -----------
| `system`    | *label* or *struct* |
| `interface` | *label* or *struct* |
| `pre`       | *label* or *struct* |
| `post`      | *label* or *struct* |
| `command`   | shell/bash command  |
| `clean`     | *boolean*           |
| `time`      | *boolean*           |
| `include`   | *path* or *list*    |
| `custom`    | `false` or *path*   |



* `system` - specifies the underlying system which is used to spawn runs
* `interface` - specifies the interface between *runner* and *worker*
* `pre` - specifies the input interface
* `post` - specifies the output interface
* `command` - the command which starts the simulation
* `clean` - whether to clean the run directory after execution
* `time` - whether to record the computation time and add it to the output data
* `file` - path to a file containing a custom worker (relative to the base directory)
* `custom` - whether the worker is custom

### ToDo
* configuration for each `system` / `interface` / `input` / `output`
  * e.g.: specify for `slurm` to handle pre and postprocessing outside of the job, or that the slurm script is custom
* split the interface into a message interface and a data interface (eg. messages might be send via rpc, the output data might be more efficient to transfer as a file)

### Details
* `worker.custom` makes all `worker` options except `command` irrelevant
* if `worker.file` is the default `worker.py`, it does not raise an error if the file is not found
* if only the input or output worker needs to be customized, the idea is to define a subclass within the `worker.file`, register the subclass with profit (via a decorator) and specify this custom worker in the config file
* for major customization the idea is to also subclass the worker but allow it to be called from it's own file (with `custom`), overriding the separation in input and output
* essential configuration of the worker needed for bootstrapping is passed with arguments and environment variables
  * `PROFIT_BASE_DIR`, `PROFIT_RUN_ID`
  * further configuration is achieved by the worker, who builds himself based on the configuration file (`profit.yaml`) he reads

### Choices
* `system`
  * `local`
  * `slurm` (planned)
* `interface`
  * `memmap`
  * `filesystem` (proposed)
  * `stdio` (proposed)
  * `jsonrpc` (proposed)
  * `sql` (proposed)
* `pre`
  * `template`
* `post`
  * `json`
  * `csv` (proposed)
  * `template` (proposed, no idea how)

## Examples

### Restructure to allow sub-options (2021-03-07)
```yaml
run:
  system:
    class: local
  interface:
    class: memmap
    path: $BASE_DIR/interface.npy
  pre:
    class: template
    path: $BASE_DIR/template
  post:
    class: json
    path: ./simulation.out
  command: ./simulation
  stdout: ./stdout
  stderr: ./stderr
  clean: true
  time: false
  include:
    - worker.py
  custom: false 
```

## Implementation
* *profit* provides two class hierarchies: `Runner` and `Worker`
  * `Runner` consists of two base classes: `InterfaceRunner` and `SystemRunner` (NotImplemented)
  * `Worker` consists of three base classes: `Interface`, `Preprocessor`, `Postprocessor`
    * in addition `Worker` can be subclassed as well, e.g. to customize the `run` method
* subclasses register themselves with a decorator, allowing the use of a global constructor based on keys
* **Question:** specify different path origins in the config file
  * via substitution `$BASE_DIR` or `{base_dir}`
  * add a link in the run directory to the base directory
  * which path is per default where?
  * `base_dir` vs `calling_dir` vs `current_run_dir`
  * path conversion together with default options? `Config` or `runner`/`worker`?
* **Question:** handle config file + default options in `runner`/`worker` or `Config`?
* **Problem:** resizing `numpy.memmap` is problematic
  * overwriting the file carries the risk of overwriting data which was just written to it (no locking, new data can still be exchanged even if the reference is older)
  * Possibility: update header in-place and append array in binary
  * Possibility 2: use `zarr` (https://zarr.readthedocs.io/en/stable/)

## Environment Variables
* `PROFIT_BASE_DIR`
* `PROFIT_CONFIG_PATH=$PROFIT_BASE_DIR/profit.yaml`
* `PROFIT_RUN_ID` - identification for each run, integer padded with zeros
* `PROFIT_ARRAY_ID` - modifier for the run id if an array of runs (e.g. *slurm job array*) is submitted
  * the *real* run id is then `RUN_ID` + `ARRAY_ID`




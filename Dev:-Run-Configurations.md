# Proposals for different run configurations
**None of the following features have been implemented yet!** [Mar 2021]

## Options
The options are stored in a *struct* / *dict*.

Usually described within the configuration file `profit.yaml` as the subgroup `run`.


| option      | type                | default    | description
| ----------- | ------------------- | ---------- | -----------
| `runner`    | *label* or *struct* | `local`    | specifies the underlying system which is used to spawn runs
| `interface` | *label* or *struct* |            | specifies the communication between *runner* and *worker*
| `pre`       | *label* or *struct* | `template` | specifies the preprocessor / how the input is supplied
| `post`      | *label* or *struct* |            | specifies the postprocessor / how the output is collected
| `command`   | shell/bash command  |            | the command which starts the simulation
| `stdout`    | `null` or *path*    | `null`     | where the simulation's stdout should be redirected to, `null` means insertion into the worker's stdout
| `stderr`    | `null` or *path*    | `null`     | where the simulation's stderr should be redirected to, `null` means insertion into the worker's stderr
| `clean`     | *boolean*           | `true`     | whether to clean the run directory after execution
| `time`      | *boolean*           | `false`    | whether to record the computation time and add it to the output data
| `include`   | *path* or *list*    | *empty*    | paths to files containing custom workers (relative to the base directory)
| `custom`    | *boolean*           | `false`    | whether the *command* integrates it's own worker (overrides most other settings)

`Runner.handle_config` processes `runner`, `include` and `custom` and calls `handle_config` for the specified `Runner`, `RunnerInterface` and default `Worker`. All other options are handled by `Worker.handle_config` and the suboptions are handled by their specified classes. `RunnerInterface` handles the `interface` suboptions instead of `Interface`.

### ToDo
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
* `runner`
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
  runner:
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
* internally data is passed around / organized using `numpy` *structured arrays*

## Environment Variables
* `PROFIT_BASE_DIR`
* `PROFIT_CONFIG_PATH=$PROFIT_BASE_DIR/profit.yaml`
* `PROFIT_RUN_ID` - identification for each run, integer (padding with zeros is done by worker)
* `PROFIT_ARRAY_ID` - modifier for the run id if an array of runs (e.g. *slurm job array*) is submitted
  * the *real* run id is then `RUN_ID` + `ARRAY_ID`

## Reserved Data Keys
The following *keys* (variable names) are used by *profit* internally.
* `DONE`
* `TIME`



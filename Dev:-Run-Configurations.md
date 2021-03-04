# Proposals for different run configurations
**None of the following features have been implemented yet!** [Mar 2021]

## Options
* `system` - specifies the underlying system which is used to spawn runs
* `interface` - specifies the interface between *runner* and *worker*
* `worker` - specifies the properties of the *worker*
  * `input` - specifies the input interface
  * `command` - the command which starts the simulation
  * `output` - specifies the output interface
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

### Default values
```yaml
run:
    system: local
    interface: numpy
    worker:
        input: template
        command: simulation
        output: json
        clean: true
        time: false
        file: worker.py
        custom: false
```

### Choices
* `system: local, slurm`
* `interface: numpy, filesystem`
* `input: template`
* `output: json, csv, template?`

## Implementation
* *profit* provides two class hierarchies: `Runner` and `Worker`
  * `Runner` consists of two base classes: `InterfaceRunner` and `SystemRunner`
  * `Worker` consists of three base classes: `InterfaceWorker`, `InputWorker`, `OutputWorker`
* subclasses register themselves with a decorator, allowing the use of a global constructor based on keys
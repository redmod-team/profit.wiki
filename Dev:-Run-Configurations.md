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

### Details
* `worker.custom` makes all `worker` options except `command` irrelevant
* if `worker.file` is the default `worker.py`, it does not raise an error if the file is not found
* if only the input or output worker needs to be customized, the idea is to define a subclass within the `worker.file`, register the subclass with profit (via a decorator) and specify this custom worker in the config file
* for major customization the idea is to also subclass the worker but allow it to be called from it's own file (with `custom`), overriding the separation in input and output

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
* `output: json, csv`

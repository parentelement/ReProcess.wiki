# Installation
Install the [ParentElement.ReProcess](https://www.nuget.org/packages/ParentElement.ReProcess) package from NuGet.  This package has no additional dependencies aside from .NET.

# Creating and Executing a Command
Commands are designed to be immutable.  A single command can be executed more than once, however, its properties cannot be changed once constructed.  If a command needs to be executed multiple times in parallel, a new command instance must be created for each parallel process.  Commands are constructed using the CommandBuilder class.  To construct a command in its simplest form, do the following:
```
var command = CommandBuilder.Create("ping").Build();
cmd.Start();
```

# Grabbing the Exit Code
In a future update, ExitCode will be exposed as a property on the command.  For now, it is simply returned by waiting for the command to complete.
```
var exitCode = await command.WaitForExitAsync();
```

# Command Options
By default, a command will have the following properties:
* Execution happens in the background
* Execution is silent (StdOut and StdErr are not redirected)
* If capturing output, messages processing is delayed 50ms per iteration
* Working Directory is the path or current working directory of the process invoking the command.
These options can all be modified when constructing the command.

## Adding arguments
Arguments can be added as a string, a collection, or independently.  The end result is the same.
### Adding an argument string
```
var command = CommandBuilder.Create("docker")
  .WithArgument("pull postgres");
```

### Adding arguments individually
```
var command = CommandBuilder.Create("docker")
  .WithArgument("pull")
  .WithArgument("postgres");
```

### Adding arguments as a collection
```
var command = CommandBuilder.Create("docker")
  .WithArguments(["pull", "postgres"]);
```

## Capturing Output
If you the process to redirect StdErr and StdOut, you must construct the command using the WithOutput option.
```
var command = CommandBuilder.Create("docker")
  .WithArgument("pull postgres")
  .WithOutput();
```

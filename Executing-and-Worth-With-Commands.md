# Executing a Command
Once you've created a command with the CommandBuilder, executing is as easy as calling Start.  The initial startup of a process happens synchronously and a true/false value is returned signaling whether the process was started successfully.

```
var started = command.Start(cancellationToken);
```

# Grabbing the Exit Code
In a future update, ExitCode will be exposed as a property on the command.  For now, it is simply returned by waiting for the command to complete.

```
var exitCode = await command.WaitForExitAsync();
```

# Processing Messages
If the .WithOutput(...) option was specified when creating the command, output messages will be supplied to an internal Channel instance, allowing for asynchronous processing using the ReadOutputAsync method.  If the process is terminated, enumeration of the output channel continues until all message have been read.  If the cancellation is requested for the supplied cancellation token, enumeration will exit gracefully.

```
await foreach (var msg in command.ReadOutputAsync(cancellationToken))
{
  if(msg.MessageType == MessageType.Error)
  {
    //Message came from StdErr
    Console.WriteLine($"Error: {msg.Data}");
  }
  else
  {
    //Message had MessageType.Output from StdOut
    Console.WriteLine($"Message: {msg.Data}");
  }
}
```

# [System.CommandLine](https://github.com/dotnet/command-line-api)

[![Nuget](https://img.shields.io/nuget/v/System.CommandLine.svg)](https://nuget.org/packages/System.CommandLine)

## Main

### Synchronous

```cs
static int Main(string[] args)
{
    var rootCommand = new RootCommand();
    // ...
    return rootCommand.InvokeAsync(args).Result;
}
```

### Asynchronous

```cs
static async Task Main(string[] args)
{
    var rootCommand = new RootCommand();
    // ...
    await rootCommand.InvokeAsync(args);
}
```

## Subcommand

- [docs](https://github.com/dotnet/command-line-api/blob/main/docs/How-To.md#add-a-subcommand-or-verb)

### Practical style

```cs
var child0 = new Command("child0");
child0.Handler = CommandHandler.Create(() => { /* do something in subcommand */ });
var child1 = new Command("child1");
child1.Handler = CommandHandler.Create(() => { /* do something in subcommand */ });
var rootCommand = new RootCommand()
{
    child0,
    child1,
};
```

## Argument ([System.CommandLine.Argument<T>](https://github.com/dotnet/command-line-api/blob/main/src/System.CommandLine/Argument%7BT%7D.cs))

```cs
var rootCommand = new RootCommand()
{
    new Argument<string>("arg"),
};
rootCommand.Handler = CommandHandler.Create<string>((arg) => { /* do something */ });
```

## Option ([System.CommandLine.Option<T>](https://github.com/dotnet/command-line-api/blob/main/src/System.CommandLine/Option%7BT%7D.cs))

- `Option<bool>` is set to `true` if Option exists, `false` otherwise. 

### Default value

- use `defaultValue` or `getDefaultValue`

### Parse value

```cs
new Option<int>(
    "--int-option",
    parseArgument: result => {
        return result.Tokens.Count > 0 ? int.Parse(result.Tokens[0].Value) : 100;
    },
    isDefault: true // true: call if option is omitted, false: otherwise
),
```

### Version

Display [AssemblyInformationalVersionAttribute.InformationalVersion](https://docs.microsoft.com/dotnet/api/system.reflection.assemblyinformationalversionattribute.informationalversion) or [AssemblyName.Version](https://docs.microsoft.com/dotnet/api/system.reflection.assemblyname.version).

#### Customization

##### Set on project file

```.csproj
<PropertyGroup>
  <InformationalVersion>0.1.0 beta</InformationalVersion>
</PropertyGroup>
```

##### Set on Source file

```cs
using System.Reflection;

[assembly: AssemblyInformationalVersion("0.1.0 beta")]
```
```.csproj
<PropertyGroup>
  <GenerateAssemblyInformationalVersionAttribute>false</GenerateAssemblyInformationalVersionAttribute>
</PropertyGroup>
```

- [Assembly info generation properties](https://docs.microsoft.com/dotnet/core/project-sdk/msbuild-props#assembly-info-generation-properties)

##### Set Option<T> for version

```cs
new Option<bool>("--version", "Display version information"),
```

## Cancelable

```cs
rootCommand.Handler = CommandHandler.Create((CancellationToken token) =>
{
    try
    {
        // ...

        token.ThrowIfCancellationRequested();
    }
    catch (OperationCanceledException) { /* canceled */ }
    return 0;
});
```
- [Cancellation in Managed Threads](https://docs.microsoft.com/dotnet/standard/threading/cancellation-in-managed-threads)


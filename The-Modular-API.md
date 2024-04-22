The Modular Assemblies Definition API (DefinitionApi from here on) is the beating heart of the framework. All communication between client mods and Modular Assemblies goes through it, and it offers several useful functions to ensure your custom assemblies work properly.

# Installation
While the DefinitionApi is [best used in the template](), it can also be used standalone in your mods. The standalone installation guide [can be found here.]() The template provides a simple project structure for using Modular Assemblies as the focus of your mod and will automatically handle loading your definitions, whereas the standalone DefinitionApi gives you more flexibility in using the framework exactly how your mod demands.

# Updating
To update your version of the DefinitionApi, copy the entire [latest API version](https://github.com/StarCoreSE/Modular-Assemblies/blob/main/Data/Scripts/AssemblyScripts/Definitions/DefinitionApi.cs) into your existing DefinitionApi.cs file and check for broken references.

# API Reference
All public methods are explained in the DefinitionApi's included documentation, but this reference will provide more details and give examples.

## API Meta
<table>
	<tr>
		<td>Object</td><td>Description</td><td>Example</td>
	</tr>
	<tr>
<td>

`void Init(IMyModContext modContext, Action onLoad = null)`

</td>
<td>Prepares the DefinitionApi for use - this *must* be called before using the API.<br>Include your mod context and an optional action to be triggered whenever the API fully loads (equivalent to OnReady).</td>
<td>

```cs
DefinitionApi defApi = new DefinitionApi();
defApi.Init(this.ModContext);
```

</td>
	</tr>
	<tr>
<td>

`int ApiVersion`

</td>
<td>The integer DefinitionApi version included in your mod.<br>The latest API can always be [obtained from here.](https://github.com/StarCoreSE/Modular-Assemblies/blob/main/Data/Scripts/AssemblyScripts/Definitions/DefinitionApi.cs)</td>
<td>

```cs
ShowNotification($"DefinitionApi {defApi.ApiVersion} loaded.");
```

</td>
	</tr>
	<tr>
<td>

`int FrameworkVersion`

</td>
<td>The integer Modular Assemblies Framework version currently loaded.</td>
<td>

```cs
ShowNotification($"Framework v{defApi.FrameworkVersion} detected.");
```

</td>
	</tr>
	<tr>
<td>

`bool IsReady`

</td>
<td>Boolean value representing whether or not the DefinitionApi is ready for use.</td>
<td>

```cs
public override void UpdateAfterSimulation()
{
    if (!defApi.IsReady)
	  return;
    // do stuff with the API
}
```

</td>
	</tr>
</table>

## Global Assembly Methods

<table>
	<tr>
		<td>Object</td><td>Description</td><td>Example</td>
	</tr>
	<tr>
<td>

`IMyCubeBlock[] GetAllParts()`

</td>
<td>Returns an array of all blocks in the world with AssemblyParts.</td>
<td>

```cs
foreach (IMyCubeBlock block in defApi.GetAllParts())
{
    // Do stuff
}
```

</td>
	</tr>
	<tr>
<td>

`int[] GetAllAssemblies()`

</td>
<td>Returns an array of all PhysicalAssembly ids in the world..</td>
<td>

```cs
ShowNotification($"{defApi.GetAllAssemblies().Count} assemblies registered.");
```

</td>
	</tr>
</table>

## Per-Assembly Methods

<table>
	<tr>
		<td>Object</td><td>Description</td><td>Example</td>
	</tr>
	<tr>
<td>

`IMyCubeBlock[] GetMemberParts(int assemblyId)`

</td>
<td>Returns an array of all member blocks in a given assembly.</td>
<td>

```cs
void RenameBlocksInAssembly(int assemblyId)
{
	foreach (IMyCubeBlock block in defApi.GetMemberParts(assemblyId))
	{
		block.DisplayNameText += $" [ASM {assemblyId}]";
	}
}
```

</td>
	</tr>
	<tr>
<td>

`IMyCubeBlock GetBasePart(int assemblyId)`

</td>
<td>Returns the base part of a given assembly. If no base part is defined or the assembly does not exist, returns null.</td>
<td>

```cs
long GetAssemblyOwner(int assemblyId)
{
    IMyCubeBlock baseBlock = defApi.GetBasePart(assemblyId);
    return baseBlock.OwnerId;
}
```

</td>
	</tr>
	<tr>
<td>

`IMyCubeGrid GetAssemblyGrid(int assemblyId)`

</td>
<td>Returns the grid a given assembly is built on, or null if the assembly is not found.</td>
<td>

```cs
defApi.GetAssemblyGrid(anAssemblyId)?.SetPosition(Vector3D.Zero);
```

</td>
	</tr>
	<tr>
<td>

`void AddOnAssemblyClose(Action<int> action)`

</td>
<td>Registers an Action triggered on assembly removal. The action is run with the Assembly's ID as an argument.</td>
<td>

```cs
defApi.AddOnAssemblyClose(AssemblyClosed);

// elsewhere
// This method will be triggered when an assembly is closed.
void AssemblyClosed(int assemblyId)
{
	ShowNotification($"Assembly {assemblyId} closed.");
}
```

</td>
	</tr>
	<tr>
<td>

`void RemoveOnAssemblyClose(Action<int> action)`

</td>
<td>Removes an Action triggered on assembly removal.</td>
<td>

```cs
defApi.RemoveOnAssemblyClose(AssemblyClosed);

// elsewhere
// This won't be triggered anymore.
void AssemblyClosed(int assemblyId)
{
	ShowNotification($"Assembly {assemblyId} closed.");
}
```

</td>
	</tr>
	<tr>
<td>

`void RecreateAssembly(int assemblyId)`

</td>
<td>Removes all blocks from the assembly and queues them for a connection check.<br>This will typically result in an identical assembly.</td>
<td>

```cs
if (buttonPressed)
{
	defApi.RecreateAssembly(anAssemblyId);
}
```

</td>
	</tr>
</table>

## Per-Part Methods

<table>
	<tr>
		<td>Object</td><td>Description</td><td>Example</td>
	</tr>
	<tr>
<td>

`IMyCubeBlock[] GetConnectedBlocks(IMyCubeBlock partBlockId, string definition, bool useCached = true)`

</td>
<td>Returns an array of parts connected to a given block. Use the `definition` parameter to select which definition name to check.<br>Note - setting useCached to false will slightly improve performance, but can be unreliable when multithreading.</td>
<td>

```cs
IMyCubeBlock[] neighborBlocks = defApi.GetConnectedBlocks(baseBlock, "Modular_Fusion");
```

</td>
	</tr>
	<tr>
<td>

`int GetContainingAssembly(IMyCubeBlock blockPart, string definition)`

</td>
<td>Returns the ID of the assembly containing a given part, or -1 if no assembly was found. Use the `definition` parameter to select which definition name to check.</td>
<td>

```cs
if (defApi.GetContainingAssembly(aBlock, "Modular_Fusion") != -1)
{
	ShowNotification("The block is in an assembly!");
}
```

</td>
	</tr>
	<tr>
<td>

`void RecreateConnections(IMyCubeBlock blockPart, string definition)`

</td>
<td>Removes a part from its assembly and queues it for a connection check.<br>This can split assemblies temporarily, and often results in no net change.</td>
<td>

```cs
if (defApi.GetContainingAssembly(aBlock, "Modular_Fusion") == -1)
{
	ShowNotification("The block is not in an assembly!");
	defApi.RecreateConnections(aBlock, "Modular_Fusion");
}
```

</td>
	</tr>
</table>
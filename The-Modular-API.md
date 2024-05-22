The Modular Assemblies Definition API (DefinitionApi from here on) is the beating heart of the framework. All communication between client mods and Modular Assemblies goes through it, and it offers several useful functions to ensure your custom assemblies work properly.

## Installation
While the DefinitionApi is best used in the [[Client Mod Template]], it can also be used standalone in your mods. The template provides a simple project structure for using Modular Assemblies as the focus of your mod and will automatically handle loading your definitions, whereas the standalone DefinitionApi gives you more flexibility in using the framework exactly how your mod demands.

Follow the steps below to add the DefinitionApi to your mod:
1. Copy the [latest API version](https://github.com/StarCoreSE/Modular-Assemblies/blob/main/Data/Scripts/AssemblyScripts/Definitions/ModularDefinitionApi.cs) into your mod's `./Data/Scripts/` subfolder.
<img src="https://github.com/StarCoreSE/Modular-Assemblies/assets/94058548/e71fff95-0db6-4b47-98cf-783903aed7f7" height=400/>

2. Create a new instance of the DefinitionApi in one of your classes:
```cs
[MySessionComponentDescriptor(MyUpdateOrder.AfterSimulation)]
internal class SessionLogic : MySessionComponentBase
{
    public ModularDefinitionApi ModularApi = new ModularDefinitionApi();

    public override void LoadData()
    {

    }
}
```

3. Initialize the API and check if it's ready.
```cs
[MySessionComponentDescriptor(MyUpdateOrder.AfterSimulation)]
internal class SessionLogic : MySessionComponentBase
{
    public ModularDefinitionApi ModularApi = new ModularDefinitionApi();

    public override void LoadData()
    {
        ModularApi.Init(ModContext); // ModContext is available to all session and gamelogic components.
    }

    public override void UpdateAfterSimulation()
    {
        if (!ModularApi.IsReady)
            return;

        // do stuff
    }
}
```

4. Use Modular Assemblies to your heart's content.

## Updating
To update your version of the DefinitionApi, copy the entire [latest API version](https://github.com/StarCoreSE/Modular-Assemblies/blob/main/Data/Scripts/AssemblyScripts/Definitions/ModularDefinitionApi.cs) into your existing DefinitionApi.cs file and check for broken references.

***

# API Reference
All public methods are explained in the DefinitionApi's included documentation, but this reference will provide more details and give examples.  
In examples, `defApi` represents an instance of the DefinitionApi. `"Modular_Fusion"` represents the name of a definition.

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

## Global Methods

<table>
	<tr>
		<td>Object</td><td>Description</td><td>Example</td>
	</tr>
	<tr>
<td>

`bool IsDebug()`

</td>
<td>Returns true if debug mode is enabled.</td>
<td>

```cs
if (defApi.IsDebug())
{
    // do stuff
}
```

</td>
	</tr>
	<tr>
<td>

`void Log(string text)`

</td>
<td>Writes a line to the Modular Assemblies log. %AppData%\Space Engineers\Storage\ModularAssemblies.log<br>Note that all log entries will include your mod's name for ease of debugging.</td>
<td>

```cs
defApi.Log("Hello World!");
```

</td>
	</tr>
	<tr>
<td>

`void AddChatCommand(string command, string helpText, Action<string[]> onTrigger)`

</td>
<td>Registers a chat command. Help page is tied into "!md help"<br>The Command parameter is the string that triggers the command. A command that looks like "!md test arg1" would have "test" as its command. <i>Commands are case insensitive.</i><br>The HelpText parameter is displayed whenever "!md help" is run.<br>The OnTrigger action is run whenever the chat command is entered. It has the following parameters:<br>-   string[] Arguments: Space-separated array representing the command input. Includes the command (i.e. "!md test arg1" would return { "test", "arg1" })</td>
<td>

```cs
// The below command is triggered with "!md mycommand"
defApi.AddChatCommand("mycommand", "Does something great.", (args) => ShowMessage("", "/stop"));
```

</td>
	</tr>
	<tr>
<td>

`void RemoveChatCommand(string command)`

</td>
<td>De-registers a chat command. Case-insensitive.</td>
<td>

```cs
// The command won't be triggered anymore.
defApi.RemoveChatCommand("mycommand");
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
<td>Returns an array of all PhysicalAssembly ids in the world.</td>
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
	<tr>
<td>

`T GetAssemblyProperty<T>(int assemblyId, string propertyName)`

</td>
<td>Returns a given property of an assembly, or the default value of T if it could not be found.<br>T must be a byte array, string, bool, or number.<br>See SetAssemblyProperty for a description of Assembly Properties.</td>
<td>

```cs
float maxHeat = defApi.GetAssemblyProperty<float>(anAssemblyId, "MaxHeat");
```

</td>
	</tr>
	<tr>
<td>

`void SetAssemblyProperty<T>(int assemblyId, string propertyName, T value)`

</td>
<td>Sets a global property of a single assembly. Properties are saved to the assembly, and are accessible by all client mods.<br>T must be a byte array, string, bool, or number.<br>If a property is set to null, its entry is removed.</td>
<td>

```cs
defApi.SetAssemblyProperty(anAssemblyId, "MaxHeat", 100);
```

</td>
	</tr>
	<tr>
<td>

`string[] ListAssemblyProperties(int assemblyId)`

</td>
<td>Lists all set properties of an assembly.</td>
<td>

```cs
string[] allPropertyNames = defApi.ListAssemblyProperties(anAssemblyId);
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

## Definition Methods

<table>
	<tr>
		<td>Object</td><td>Description</td><td>Example</td>
	</tr>
	<tr>
<td>

`string[] RegisterDefinitions(DefinitionDefs.DefinitionContainer definitionContainer)`

</td>
<td>Registers a set of definitions with Modular Assemblies Framework. Returns an array of newly created definition names.<br>Note - this also registers actions within the definitions.<br>[Read more about definitions here.](https://github.com/StarCoreSE/Modular-Assemblies/wiki/The-Modular-Definition)</td>
<td>

```cs
DefinitionContainer StoredDef = ModularDefinition.GetBaseDefinitions();
ModularDefinition.ModularApi.RegisterDefinitions(StoredDef);
```

</td>
	</tr>
	<tr>
<td>

`bool UnregisterDefinition(string definitionName)`

</td>
<td>Unregisters a definition and removes all assemblies/parts referencing it. Returns true if the definition exists, and false if it does not.<br>[Read more about definitions here.](https://github.com/StarCoreSE/Modular-Assemblies/wiki/The-Modular-Definition)</td>
<td>

```cs
defApi.UnregisterDefinition("Modular_Fusion");
```

</td>
	</tr>
	<tr>
<td>

`string[] GetAllDefinitions()`

</td>
<td>Returns a list of all registered definition names.</td>
<td>

```cs
foreach (string defName in defApi.GetAllDefinitions())
{
	ShowMessage("", "Found definition " + defName);
}
```

</td>
	</tr>
	<tr>
<td>

`void RegisterOnPartAdd(string definitionName, Action<int, IMyCubeBlock, bool> action)`

</td>
<td>Registers an action to be triggered when a part is added.<br>The action is triggered with the following arguments:<br>-   int PhysicalAssemblyId: The unique ID of the assembly containing this block.<br>-   IMyCubeBlock newBlock: The freshly placed block.<br>-   bool IsBaseBlock: If a base block is defined, this value will be true for that subtype.</td>
<td>

```cs
defApi.RegisterOnPartAdd("Modular_Fusion", OnPartAdd);

// later

void OnPartAdd(int physicalAssemblyId, IMyCubeBlock newBlock, bool isBaseBlock)
{
    // do stuff
}
```

</td>
	</tr>
	<tr>
<td>

`void RegisterOnPartRemove(string definitionName, Action<int, IMyCubeBlock, bool> action)`

</td>
<td>Registers an action to be triggered when a part is removed.<br>The action is triggered with the following arguments:<br>-   int PhysicalAssemblyId: The unique ID of the assembly containing this block.<br>-   IMyCubeBlock newBlock: The freshly removed block.<br>-   bool IsBaseBlock: If a base block is defined, this value will be true for that subtype.</td>
<td>

```cs
defApi.RegisterOnPartRemove("Modular_Fusion", OnPartRemove);

// later

void OnPartRemove(int physicalAssemblyId, IMyCubeBlock newBlock, bool isBaseBlock)
{
    // do stuff
}
```

</td>
	</tr>
	<tr>
<td>

`void RegisterOnPartDestroy(string definitionName, Action<int, IMyCubeBlock, bool> action)`

</td>
<td>Registers an action to be triggered when a part is destroyed. Triggered immediately after OnPartRemove if a block was destroyed.<br>The action is triggered with the following arguments:<br>-   int PhysicalAssemblyId: The unique ID of the assembly containing this block.<br>-   IMyCubeBlock newBlock: The freshly destroyed block.<br>-   bool IsBaseBlock: If a base block is defined, this value will be true for that subtype.</td>
<td>

```cs
defApi.RegisterOnPartDestroy("Modular_Fusion", OnPartDestroy);

// later

void OnPartDestroy(int physicalAssemblyId, IMyCubeBlock newBlock, bool isBaseBlock)
{
    // do stuff
}
```

</td>
	</tr>
	<tr>
<td>

`void UnregisterOnPartAdd(string definitionName, Action<int, IMyCubeBlock, bool> action)`

</td>
<td>Unregisters an action to be triggered when a part is placed. The action will not be called anymore if it was previously registered.</td>
<td>

```cs
defApi.UnregisterOnPartAdd("Modular_Fusion", OnPartAdd);

// later
// This function won't get called anymore.
void OnPartAdd(int physicalAssemblyId, IMyCubeBlock newBlock, bool isBaseBlock)
{
    // do stuff
}
```

</td>
	</tr>
	<tr>
<td>

`void UnregisterOnPartRemove(string definitionName, Action<int, IMyCubeBlock, bool> action)`

</td>
<td>Unregisters an action to be triggered when a part is removed. The action will not be called anymore if it was previously registered.</td>
<td>

```cs
defApi.UnregisterOnPartRemove("Modular_Fusion", OnPartRemove);

// later
// This function won't get called anymore.
void OnPartRemove(int physicalAssemblyId, IMyCubeBlock newBlock, bool isBaseBlock)
{
    // do stuff
}
```

</td>
	</tr>
	<tr>
<td>

`void UnregisterOnPartDestroy(string definitionName, Action<int, IMyCubeBlock, bool> action)`

</td>
<td>Unregisters an action to be triggered when a part is destroyed. The action will not be called anymore if it was previously registered.</td>
<td>

```cs
defApi.UnregisterOnPartDestroy("Modular_Fusion", OnPartDestroy);

// later
// This function won't get called anymore.
void OnPartDestroy(int physicalAssemblyId, IMyCubeBlock newBlock, bool isBaseBlock)
{
    // do stuff
}
```

</td>
	</tr>
</table>
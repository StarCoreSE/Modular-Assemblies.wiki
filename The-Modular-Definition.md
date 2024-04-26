The Modular Definition is the "blueprint" that tells Modular Assemblies Framework how to construct your assemblies. They are created in client mods and registered over [the DefinitionApi](https://github.com/StarCoreSE/Modular-Assemblies/wiki/The-Modular-API).

The definition template can be found in `DefinitionDefs.ModularPhysicalDefinition`, and registered via `DefinitionApi.RegisterDefinition();`

# Definition Reference

<table>
	<tr>
		<td>Object</td><td>Description</td>
	</tr>
	<tr>
<td>

`string Name`

</td>
<td>The unique name representing this definition. This is used in several DefinitionApi calls.</td>
	</tr>
	<tr>
<td>

`Action OnInit`

</td>
<td>Parameterless action triggered whenever the definition is first loaded.</td>
	</tr>
	<tr>
<td>

`Action<int, IMyCubeBlock, bool> OnPartAdd`

</td>
<td>Registers an action to be triggered when a part is added.<br>The action is triggered with the following arguments:<br>- int PhysicalAssemblyId: The unique ID of the assembly containing this block.<br>- IMyCubeBlock newBlock: The freshly placed block.<br>- bool IsBaseBlock: If a base block is defined, this value will be true for that subtype.</td>
	</tr>
	<tr>
<td>

`Action<int, IMyCubeBlock, bool> OnPartRemove`

</td>
<td>Registers an action to be triggered when a part is removed.<br>The action is triggered with the following arguments:<br>- int PhysicalAssemblyId: The unique ID of the assembly containing this block.<br>- IMyCubeBlock newBlock: The freshly removed block.<br>- bool IsBaseBlock: If a base block is defined, this value will be true for that subtype.</td>
	</tr>
	<tr>
<td>

`Action<int, IMyCubeBlock, bool> OnPartDestroy`

</td>
<td>Registers an action to be triggered when a part is destroyed. Triggered immediately after OnPartRemove if a block was destroyed.<br>The action is triggered with the following arguments:<br>- int PhysicalAssemblyId: The unique ID of the assembly containing this block.<br>- IMyCubeBlock newBlock: The freshly destroyed block.<br>- bool IsBaseBlock: If a base block is defined, this value will be true for that subtype.</td>
	</tr>
	<tr>
<td>

`string BaseBlockSubtype`

</td>
<td>The primary block of an Assembly. Make sure this is a subtype referenced in AllowedBlockSubtypes OR null.<br>If this is set, assemblies will NOT be created until the baseblock exists. If the baseblock of an assembly is destroyed, disconnected assembly parts will be removed from the assembly.</td>
	</tr>
	<tr>
<td>

`string[] AllowedBlockSubtypes`

</td>
<td>The list of all block subtypes this assembly can contain.</td>
	</tr>
	<tr>
<td>

`Dictionary<string, Dictionary<Vector3I, string[]>> AllowedConnections`

</td>
<td>Allowed connection directions, measured in blocks. If an allowed SubtypeId is not included here, connections are allowed on all sides. If the connection type whitelist is empty, all allowed subtypes may connect on that side.<br>The first key set are subtypes, and the second dictionary set maps grid position offsets to allowed SubtypeIds; if you wanted to connect to a part 3 blocks from the center, you would use [new Vector3I(0, 0, -3)</td>
	</tr>
</table>
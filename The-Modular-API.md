The Modular Assemblies Definition API (DefinitionApi from here on) is the beating heart of the framework. All communication between client mods and Modular Assemblies goes through it, and it offers several useful functions to ensure your custom assemblies work properly.

# Installation
While the DefinitionApi is [best used in the template](), it can also be used standalone in your mods. The standalone installation guide [can be found here.]() The template provides a simple project structure for using Modular Assemblies as the focus of your mod and will automatically handle loading your definitions, whereas the standalone DefinitionApi gives you more flexibility in using the framework exactly how your mod demands.

# Updating
TODO; basically just copy-paste the [latest API version](https://github.com/StarCoreSE/Modular-Assemblies/blob/main/Data/Scripts/AssemblyScripts/Definitions/DefinitionApi.cs) into your existing API file and check for broken references.

# API Reference
All public methods are explained in the DefinitionApi's included documentation, but this reference will provide more details and give examples.

## API Metainfo
<table>
	<tr>
		<td>Object</td><td>Description</td><td>Example</td>
	</tr>
	<tr>
		<td>`void Init(IMyModContext modContext, Action onLoad = null)`</td>
		<td>Prepares the DefinitionApi for use - this *must* be called before using the API.<br>Include your mod context and an optional action to be triggered whenever the API fully loads (equivalent to OnReady).</td>
		<td>
		```cs
		DefinitionApi defApi = new DefinitionApi();
		defApi.Init(this.ModContext);
		```
		</td>
	</tr>
	<tr>
		<td>`int ApiVersion`</td>
		<td>The integer DefinitionApi version included in your mod.<br>The latest API can always be [obtained from here.](https://github.com/StarCoreSE/Modular-Assemblies/blob/main/Data/Scripts/AssemblyScripts/Definitions/DefinitionApi.cs)</td>
		<td>
		```cs
		MyAPIGateway.Utilities.ShowNotification($"DefinitionApi {defApi.ApiVersion} loaded.");
		```
		</td>
	</tr>
	<tr>
		<td>`int FrameworkVersion`</td>
		<td>The integer Modular Assemblies Framework version currently loaded.</td>
		<td>
		```cs
		MyAPIGateway.Utilities.ShowNotification($"Modular Assemblies version {defApi.FrameworkVersion} detected.");
		```
		</td>
	</tr>
	<tr>
		<td>`bool IsReady`</td>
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
	<tr>
		<td>`Action OnReady`</td>
		<td>An action triggered whenever the DefinitionApi is ready to be used. This may be triggered at any time after you call Init().</td>
		<td>TODO example</td>
	</tr>
</table>
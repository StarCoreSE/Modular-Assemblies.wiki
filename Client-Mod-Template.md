The Client Mod Template provides an easy way to get started using Modular Assemblies without having to set everything up yourself. If this is your first time working with Modular Assemblies, you should definitely check out [[Getting Started with Modular Assemblies]] first.

# Installation
1. Download `Visual Studio 2022` from <https://visualstudio.microsoft.com/>.
1. Clone the template from <https://github.com/StarCoreSE/Modular-Assemblies-Client-Mod-Template>.
    1. Select `Use This Template` -> `Create a New Repository`.<br><br>
        <img src="https://github.com/StarCoreSE/Modular-Assemblies/assets/94058548/a56c7214-f462-4075-b2f2-12c8f96689cc" height=500/>
    1. Give your repository a good name and description, then click `Create repository`.<br><br>
        <img src="https://github.com/StarCoreSE/Modular-Assemblies/assets/94058548/6d9bd73b-29e3-4f14-be86-087a1348a913" height=500/>
    1. Now download the repository. You can do this through Github Desktop, Visual Studio, or by directly downloading the .zip file. Make sure that you put it in your `Mods` folder, located in `%appdata%\Space Engineers\Mods`.<br><br>
        <img src="https://github.com/StarCoreSE/Modular-Assemblies/assets/94058548/be81688d-06b6-4026-8829-23cf522440dd" height=500/>
1. Open your freshly created mod in Visual Studio. (open `./Modular Assemblies Client Mod Template.sln`)
1. In Visual Studio, open `.\Data\Scripts\ModularAssemblies\` and ensure that `.\Communication\`, `.\ExampleDefinition.cs`, and `.\MasterDefinition.cs` are all present. Open `ExampleDefinition.cs`.<br><br>
    <img src="https://github.com/StarCoreSE/Modular-Assemblies/assets/94058548/6e0b3c2f-d0db-434d-ba7e-6dfd19ae6da6" height=500/>
1. This is a standard Modular Assemblies definition file, with a couple of fields filled in and basic functions added. You can read more about the definition file here: [[The Modular Definition]]
1. Open `MasterDefinition.cs`. This is where you list each of the definitions you want loaded.<br><br>
    <img src="https://github.com/StarCoreSE/Modular-Assemblies/assets/94058548/9a0fffbd-a63a-466d-ac8d-8b7cb557cec4" height=250/>
1. For now, minimize Visual Studio and open Space Engineers. Go ahead and create a new world, and stop at the Mods selection screen.
1. [Subscribe to Modular Assemblies Framework](https://steamcommunity.com/sharedfiles/filedetails/?id=3130656054) on the workshop and add it to your world.
1. Add your new mod to the world by double-clicking on it. It will have a house icon (see below); if you can't find it, go back to Step 2 and make sure you put it in the `Mods` folder.<br><br>
    <img src="https://github.com/StarCoreSE/Modular-Assemblies/assets/94058548/1664bc5d-b6c0-42c4-8c7b-eac77e6148fe" height=500/>
1. Click `OK` and load the world. You should see a few messages pop up in chat; if not, go back to the previous step.<br><br>
    ![image](https://github.com/StarCoreSE/Modular-Assemblies/assets/94058548/92556018-bf0a-4a1b-8001-95f9f821c6f9)
1. If both chat messages showed up, congrats! You're well on the way to creating your own Modular Assemblies Client Mod.  

# Next Steps

From here, edit the mod as you see fit. Check out the rest of the wiki for help writing your mod - if you still have questions, make [a new discussion post](https://github.com/StarCoreSE/Modular-Assemblies/discussions/new/choose) and we'll try to help you out.  
When you end up releasing it, shoot `@aristeas.` a message on discord and I'll make sure to list your mod in the [[Client Mod List]].
# Good luck, and happy modding!
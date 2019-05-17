Community Trait Icons includes a lightweight plugin that handles parsing the configuration file and loading the icon textures, so you don't have to!

This parsing occurs when the game loads into the main menu scene, after which you can simply use the kerbal's specialization type to lookup the corresponding icon settings from Community Trait Icons.

:warning: **IMPORTANT:** See [Obtaining a Kerbal's specialization class type](./Obtaining-a-Kerbal's-specialization-class-type-(ExperienceTrait-name)) for gotchas in the KSP API.

The icon setting for each specialization type consists of the icon [`texture`](https://docs.unity3d.com/ScriptReference/Texture2D.html) and [`color`](https://docs.unity3d.com/ScriptReference/Color.html). However, there are also convenience functions available to help you set up the icon as a [`Sprite`](https://docs.unity3d.com/ScriptReference/Sprite.html), as well as [`DialogGUIImage`](https://www.kerbalspaceprogram.com/api/class_dialog_g_u_i_image.html) or [`DialogGUISprite`](https://www.kerbalspaceprogram.com/api/class_dialog_g_u_i_sprite.html) if you're using KSP's [`PopupDialog` system](http://forum.kerbalspaceprogram.com/index.php?showtopic=149324). If you're looking to inject the icon into the stock GUI, there are functions for attaching an [`UI.Image`](https://docs.unity3d.com/ScriptReference/UI.Image.html) component with the icon to an existing `GameObject`, and for generating a `GameObject` containing the icon image from scratch. Look in [`KerbalTraitSetting.cs`](https://github.com/cake-pie/CommunityTraitIcons/blob/master/Source/KerbalTraitSetting.cs) for all these functions.

You have two options for connecting to Community Trait Icons:

If the icons are crucial to your mod, which cannot function properly without them, then it is appropriate to create a hard dependency to Community Trait Icons. Simply add a reference to `CommunityTraitIcons.dll` in your build, and call the namespace `CommunityTraitIcons` directly in your code. Make sure to specify [`KSPAssemblyDependency`](https://kerbalspaceprogram.com/api/class_k_s_p_assembly_dependency.html) in your `AssemblyInfo.cs` file, e.g.:
```
[assembly: KSPAssemblyDependency("CommunityTraitIcons", 1, 0)]
```

If the icons are an optional feature in your mod, it is more appropriate to use reflection. Include the Community Trait Icons [wrapper class](https://github.com/cake-pie/CommunityTraitIcons/blob/master/Source/CTIWrapper.cs) in your build and change its namespace to correspond with your mod. Call `CTIWrapper.initCTIWrapper()` to try to find Community Trait Icons using reflection. This will return `true` or `false` depending on whether CTI is installed or not.  

:warning: Note: `CTIWrapper.CTI` is `null` if `initCTIWrapper()` returns `false`. Do not proceed beyond this point if the wrapper reports that CTI is not installed.

Once you know that the end user does have CTI installed, you should query `CTIWrapper.CTI.Loaded` to check that the icons have been loaded successfully. Note that CTI's addon is set up as `KSPAddon.Startup.MainMenu`, so the icons are loaded when KSP enters the main menu scene, at which point this flag will change from `false` to `true`. Once you've determined that CTI is ready, you can call the other functions in the wrapper class to access the rest of the functionality.  

In general, it is advised that you perform the initialization once, and set a flag to indicate that CTI is present and loaded:
```
bool useCTI = false; // in your "main" class

// as part of general initialization code e.g. inside Start() / OnStart()
useCTI = CTIWrapper.initCTIWrapper() && CTIWrapper.CTI.Loaded;
```
You can then subsequently test the flag to activate CTI-specific features of your mod:
```
if (useCTI) {
    // obtain icons from CTI; use them in your UI.
}
```

Do not hesitate to stop by the [forum thread](http://forum.kerbalspaceprogram.com/index.php?showtopic=162509) and ask if you're unsure about anything, or just to get in touch before you start! The available documentation is by no means comprehensive, and existing code examples may not cover all possible situations, but I'd be happy to advise based on your particular use case.

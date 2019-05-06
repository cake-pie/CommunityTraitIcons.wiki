The icons and colors in Community Trait Icons are stored in config files following KSP's [CFG file format](https://wiki.kerbalspaceprogram.com/wiki/CFG_File_Documentation).

Community Trait Icons settings use a simple format that looks like this:

```
CommunityTraitIcons
{

	Trait
	{
		name = Pilot
		color = 0.858823478,0.345097989,0.337254912,1
		icon = CommunityTraitIcons/Icons/pilotIcon
	}

	Trait
	{
		name = Engineer
		color = 0.835294127,0.713725507,0.0392156914,1
		icon = CommunityTraitIcons/Icons/engineerIcon
	}

	Trait
	{
		name = Scientist
		color = 0.247058794,0.50980401,0.615686297,1
		icon = CommunityTraitIcons/Icons/scientistIcon
	}

	Trait
	{
		name = Tourist
		color = 0.360784292,0.545098126,0.0823529437,1
		icon = CommunityTraitIcons/Icons/touristIcon
	}
}
```

The outermost `CommunityTraitIcons` node serves as a container for the many individual `Trait` nodes, each holding settings for one crew specialization type.

Within a `Trait` node:
- `name` specifies the crew specialization type that the setting is for.  
This must match exactly the `name` in the `EXPERIENCE_TRAIT` node that defines the crew specialization type.
- `color` encodes the color to be used for the icon in [Unity's RGBA format](https://docs.unity3d.com/ScriptReference/Color.html), where each number can range from 0 to 1.  
Generally, the alpha value A is left at `1` for full opacity.  
examples:
  - `1.0,0.0,0.0,1` is bright red
  - `1.0,1.0,0.0,1` is yellow
  - `1.0,0.0,1.0,1` is hot fuschia
- `icon` specifies the [`GameDatabase`](https://kerbalspaceprogram.com/api/class_game_database.html) url of the icon to be used.  
For example, `CommunityTraitIcons/Icons/pilotIcon` corresponds to `GameData/CommunityTraitIcons/Icons/pilotIcon.dds`  
Icons should be square dimensions in order to avoid distortion, and in grayscale with transparency, so that they can be tinted depending on the color setting. For details on icon requirements and file format, see [here](./Adding-icons-for-custom-crew-types-defined-by-your-mod).

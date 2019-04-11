To fetch the correct icon for a Kerbal from Community Trait Icons, you need to know what their specialization/class ([`ExperienceTrait`](https://kerbalspaceprogram.com/api/class_experience_1_1_experience_trait.html)) is. Because KSP supports localization in several languages other than English, special care must be taken to ensure that you use the _unlocalized_ (internal identifier) version of this, and **not** the _localized_ (for display) version.

**CAUTION:** In particular, note that `ExperienceTrait.`[`TypeName`](https://kerbalspaceprogram.com/api/class_experience_1_1_experience_trait.html#a8e47b2aecc32b6c332b73ce43ca87c4f) appears to be bugged!

These options are known to work:
* `ProtoCrewMember.`[`trait`](https://kerbalspaceprogram.com/api/class_proto_crew_member.html#ae803a47e5f10414d3d2750ba6a62739f)
* `ExperienceTrait.`[`Config`](https://kerbalspaceprogram.com/api/class_experience_1_1_experience_trait.html#acd4de427bb62325e5a412fd2810ed100)`.`[`Name`](https://kerbalspaceprogram.com/api/class_experience_1_1_experience_trait_config.html#acfac09da55d54136ac5aa26d843bacb6)

This looks like it might have been intended to be unlocalized, but is in fact not! Do **not** use it:
* `ExperienceTrait.`[`TypeName`](https://kerbalspaceprogram.com/api/class_experience_1_1_experience_trait.html#a8e47b2aecc32b6c332b73ce43ca87c4f)

On the other hand, these are definitely supposed to be localized, and appear to be working as intended:
* `ProtoCrewMember.`[`GetLocalizedTrait()`](https://kerbalspaceprogram.com/api/class_proto_crew_member.html#abfa2396b8dc44c34a068da73e6bf98a0)
* `ExperienceTrait.`[`Title`](https://kerbalspaceprogram.com/api/class_experience_1_1_experience_trait.html#a059541e47b314bf0395f483863b18486)
* `ExperienceTrait.`[`Config`](https://kerbalspaceprogram.com/api/class_experience_1_1_experience_trait.html#acd4de427bb62325e5a412fd2810ed100)`.`[`Title`](https://kerbalspaceprogram.com/api/class_experience_1_1_experience_trait_config.html#aa1f9c212a43a2e884e4a37ec6b17d55b)

If you are not working with a specific Kerbal, the following lists of available specializations will yield unlocalized strings:
* `GameDatabase.Instance.`[`ExperienceConfigs`](https://kerbalspaceprogram.com/api/class_game_database.html#aed22d12832a88871b5bd96dc87e026be)`.`[`TraitNames`](https://kerbalspaceprogram.com/api/class_experience_1_1_experience_system_config.html#ac42442851d70296a97b0536d09b861b6), or
* `GameDatabase.Instance.`[`ExperienceConfigs`](https://kerbalspaceprogram.com/api/class_game_database.html#aed22d12832a88871b5bd96dc87e026be)`.`[`TraitNamesNoTourist`](https://kerbalspaceprogram.com/api/class_experience_1_1_experience_system_config.html#ad873ede6bed63ffc30c51a2564bbc1ef)

***

Here is some debug code that you can run for yourself to verify this.  
It adds the command `/etdt` to the debug console:
```
using System;
using UnityEngine;
using KSP.UI.Screens.DebugToolbar;

namespace ExperienceTraitDebug
{
	[KSPAddon(KSPAddon.Startup.SpaceCentre, false)]
	public class DebugConsole : MonoBehaviour

	{
		private const string Command = "etdt";
		private const string HelpString = "ExperienceTrait debug tool.";
		private void Awake()
		{
			DebugScreenConsole.AddConsoleCommand(Command, OnCommand, HelpString);
		}
		private void OnDestroy()
		{
			DebugScreenConsole.RemoveConsoleCommand(Command);
		}
		private void OnCommand(string argStr)
		{
			ProtoCrewMember pcm = HighLogic.CurrentGame.CrewRoster[0];
			Log("Trait Variables in {0}: \r\n  pcm.t    {1}\r\n  pcm.glt  {2}\r\n  et.tn    {3}\r\n  et.t     {4}\r\n  et.c.n   {5}\r\n  et.c.t   {6}\r\n  gd.ec.tn   {7}\r\n  gd.ec.tnnt {8}",
				Versioning.GetVersionStringFull(),
				pcm.trait,
				pcm.GetLocalizedTrait(),  // note: not in KSP 1.3.X, will throw MissingMethodException
				pcm.experienceTrait.TypeName,
				pcm.experienceTrait.Title,
				pcm.experienceTrait.Config.Name,
				pcm.experienceTrait.Config.Title,
				GameDatabase.Instance.ExperienceConfigs.TraitNames[0],
				GameDatabase.Instance.ExperienceConfigs.TraitNamesNoTourist[0]
			);
		}
		private void Log(string msg, params object[] args)
		{
			Debug.LogFormat($"[DEBUG] {msg}", args);
		}
	}
}
```

And produces the following output for various versions of KSP (tested with Japanese localization):
```
[DEBUG] Trait Variables in 1.3.1.1891 (WindowsPlayer x64): 
  pcm.t    Pilot
  pcm.glt  // n/a
  et.tn    パイロット
  et.t     パイロット
  et.c.n   Pilot
  et.c.t   パイロット
  gd.ec.tn   Pilot
  gd.ec.tnnt Pilot

[DEBUG] Trait Variables in 1.4.5.2243 (WindowsPlayer x64): 
  pcm.t    Pilot
  pcm.glt  パイロット
  et.tn    パイロット
  et.t     パイロット
  et.c.n   Pilot
  et.c.t   パイロット
  gd.ec.tn   Pilot
  gd.ec.tnnt Pilot

[DEBUG] Trait Variables in 1.5.1.2335 (WindowsPlayer x64): 
  pcm.t    Pilot
  pcm.glt  パイロット
  et.tn    パイロット
  et.t     パイロット
  et.c.n   Pilot
  et.c.t   パイロット
  gd.ec.tn   Pilot
  gd.ec.tnnt Pilot

[DEBUG] Trait Variables in 1.6.1.2401 (WindowsPlayer x64): 
  pcm.t    Pilot
  pcm.glt  パイロット
  et.tn    パイロット
  et.t     パイロット
  et.c.n   Pilot
  et.c.t   パイロット
  gd.ec.tn   Pilot
  gd.ec.tnnt Pilot

[DEBUG] Trait Variables in 1.7.0.2483 (WindowsPlayer x64): 
  pcm.t    Pilot
  pcm.glt  パイロット
  et.tn    パイロット
  et.t     パイロット
  et.c.n   Pilot
  et.c.t   パイロット
  gd.ec.tn   Pilot
  gd.ec.tnnt Pilot
```

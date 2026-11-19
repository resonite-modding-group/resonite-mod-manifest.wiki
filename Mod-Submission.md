# How to make a submission to the manifest

## Prerequisites

You will need git or a GUI Client, check the [git website](https://git-scm.com/downloads/guis) for a list. Can also be done directly on github.

## Fork the Repo
* Go to the GitHub repository.
* Click on the [Fork](https://github.com/resonite-modding-group/resonite-mod-manifest/fork) button in the top right corner.

## Clone Your Fork
* Open your forked repository on GitHub.
* Click on the Green "<> Code" button and copy the repository URL.

![Image of the Clone code window in github](https://github.com/resonite-modding-group/resonite-mod-manifest/assets/7883807/dd60188e-92b6-42a6-be85-16905848ad78)

* Use this URL to clone the repo locally with either git or a GUI client of your choice
  * With git, in a terminal navigate to the location you'd where you want the cloned directory.
```bash
git clone https://github.com/YOUR-USERNAME/resonite-mod-manifest.git
```
  * If you are using a GUI client, this step may vary:
  * In [Github Desktop](https://desktop.github.com/) and [Fork](https://git-fork.com/) as examples, this is under `File > Clone...`<br>
  ![github desktop](https://github.com/resonite-modding-group/resonite-mod-manifest/assets/7883807/7856e5b1-9be6-4663-abec-bb4f4c904fc1)
  ![git-fork](https://github.com/resonite-modding-group/resonite-mod-manifest/assets/7883807/a6b6cf0b-f12e-4707-bb9f-53da360d1558)

Addition information can be found in the [Github docs on Cloning](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository)

## Creating your Author Folder
* Duplicate the 'com.example' folder or make a new folder matching the structure.
* Name the new folder to match your 'author id', this is typically a [reverse domain name](https://en.wikipedia.org/wiki/Reverse_domain_name_notation) such as `com.example`
  * If you don't own a domain, you can use your github username here as well
  * This should prefix harmony ids inside of your mod, example: `new Harmony("com.example.ExampleMod")`
* Inside this folder will be an `author.json` file if you duplicated from 'com.example' otherwise copy the contents from it. Edit this with your own information.
* This will only need to be done once, even if you have multiple mods

Note: comments provided below aren't valid in json and will need to be excluded.
```json5
{
	"author": {
		"ExampleAuthor": { // Replace 'ExampleAuthor' with your display name
			"url": "https://github.com/resonite-modding-group", // Replace with a link to your github or author page
			"icon": "https://github.com/resonite-modding-group.png", // (Optional) Image icon, github provides a dynamic url to your icon by just adding '.png' to the end
			"support": "", // (Optional) Link for where users can support your work, such as ko-fi/patreon
			"website": "" // (Optional) Link to a personal website
		}
	}
}
```

## Creating Mod Entries
* Inside your author folder there is an `ExampleMod` folder, if you don't have one, you can make a new folder or copy it from `com.example`
* Rename the `ExampleMod` folder to the name of your mod
* Inside this folder will be an `info.json` file. Edit this with your own information.
* Each additional mod will need its own folder and `info.json` file

Note: comments provided below aren't valid in json and will need to be excluded.
```json5
{
	"name": "ExampleMod", // The name of your mod
	"id": "com.example.ExampleMod", // The id of your mod, typically a reverse domain name is used here followed by the name of your mod. This should match the harmony id used by your mod if any
	"description": "Description of your mod", // A brief description of what your mod does 
	"category": "Misc", // The category your mod falls into, if unsure or it doesn't fit into an existing category, use 'Misc'
	"sourceLocation": "https://github.com/resonite-modding-group/ExampleMod", // (Optional) Where can your mod source code be found
	"versions": { // All of your version will be under here
		"1.0.0": { // Semver version of your mod, this must match the Version in your mod
			"releaseUrl": "https://github.com/resonite-modding-group/ExampleMod/releases/tag/1.0.0", // Url for where this specific version can be found
			"artifacts": [ // All files for your mod
				{
					"url": "https://github.com/resonite-modding-group/ExampleMod/releases/download/1.0.0/ExampleMod.dll", // The download link for this file.
					"filename": "ExampleMod.dll", // (Optional) Override for what to call this file, otherwise based off of the url.
					"installLocation": "/", // (Optional) Where to put this file, based on the Resonite Install directory, should be assumed "/rml_mods" when not provided
					"sha256": "0000000000000000000000000000000000000000000000000000000000000000" // sha256 hash of this file.
				}
			]
		}
	},
	"website": "https://example.com/" // (Optional) Website for this specific mod, if different than the repo
}
```
The id used should follow [reverse domain name notation](https://en.wikipedia.org/wiki/Reverse_domain_name_notation) such as `com.example.ExampleModName` for a mod that is named `ExampleModName` and under your author folder. If harmony is used in the mod, this same id should be set for it as described in the author folder section.

Categories available are described on [[Categories|Categories]].

The version set here must be the same as within your mod file for the `ResoniteMod.Version` like in [ResoniteMod.Version for ExampleMod](https://github.com/resonite-modding-group/ExampleMod/blob/main/ExampleMod/ExampleMod.cs#L11) as well as your `AssemblyVersion` and `AssemblyFileVersion` commonly set within [AssemblyInfo.cs](https://github.com/resonite-modding-group/ExampleMod/blob/main/ExampleMod/Properties/AssemblyInfo.cs). If the assembly data is set correctly, you should also be able to see the version on the file details window. (Right click > Properties > Details)

![d24778740f](https://github.com/user-attachments/assets/20a75d09-7524-4a18-998c-3ba06d92588a)


The `sha256` hash can be generated in a number of ways:
- [Github's](https://github.blog/changelog/2025-06-03-releases-now-expose-digests-for-release-assets/) auto generated hash when you add a file to a release (Make sure to remove the leading `sha256:` when copying)<br>
<img width="966" height="196" alt="image" src="https://github.com/user-attachments/assets/49818e72-2053-4468-9836-dcdb3166b2e0" /><br>
- [Resolute's](https://github.com/Gawdl3y/Resolute) built in hash tool (Enable mod authoring tools under advanced settings.)<br>
<img width="385" height="164" alt="8484fb4a17" src="https://github.com/user-attachments/assets/0bf013fd-d182-457a-975c-495125d28b95" /><br>
- Running Resonite with your mod loaded, RML will add the sha hash into your logs
```
[INFO] [ResoniteModLoader] Loaded mod [ExampleMod/1.0.0] (ExampleMod.dll) by ExampleAuthor with Sha256: FFAFB1C38BDE32229BDB7AC088644242CE481615126CA11786A4F4CB11B4DEF4
```
- Using tools directly on your computer such as powershell. 
```ps1
Get-FileHash C:\Path\To\Your\Mod.dll
```
- Uploading to an online tool such as https://emn178.github.io/online-tools/sha256_checksum.html

## Tagging
In addition to the details already filled out, tags can optionally be added to assist with searching for your mod. These should be alternative terms that describe part of the mod but don't already exist within the name or description.

* Not already contained in the name or description
* Lowercase
* Separate words
  * Using 'eye' and 'tracking' instead of 'eyetracking'
* Spelling in 'American English' for consistency
  * Using 'color' instead of 'colour'
* Use singular terms over plural forms
  * May be a few exceptions where the common term that someone would search for is plural such as 'stats'

For example, if you have a mod that changes full body tracking in some manner but refer to it as 'FBT' in the name and description, adding the tags 'full', 'body', 'tracking' can help users find it without needing to know to try fbt

```json5
{
	"name": "ExampleFBTMod",
	"id": "com.example.ExampleFBTMod",
	"description": "A mod that does something with FBT",
	"tags": [
        "full",
        "body",
        "tracking",
        "calibration"
    ],
...
```

Do keep the count of tags sensible, your reviewer may request that you reduce the count if there are many or unnecessary tags. Having 2-5 should be sufficient although adding tags is not required.

## Platforms
If your mod targets a specific platform such as only working on a headless or only being needed on wine/proton then add them within the "platforms" property. If the mod likely works on any platform this can be omitted, this can be adjusted later if it changes or discovered that a specific platform doesn't work.

```json5
...
"platforms": [
    "headless"
],
...
```

Available options are "android", "headless", "linux", "linux-native", "linux-wine", "windows", "other". 

## Dependencies and Conflicts
Starting with with `dependencies`, currently the following specifiers should be expected, should these be changed in the future, entries in the manifest will be updated.

`1.2.3` - Matching exact version only <br>
`^1.2.3` - Matching 'compatible' versions equal to or higher than specified but not the next major version, ie 2.0.0<br>
`1.x.x` / `2.*.*` - 'x' and '*' characters can be used as a wild card to match any version in the segment<br>
`*` - can be used when any/all versions would need to be matched<br>

Most dependencies will either be in the form of `^1.2.3` or `1.2.*` and many conflicts will be `*`
```json5
...
"versions": {
    "1.0.0":{
...
        "dependencies": {
            "com.example.ExampleMod": {
                "version": "^1.2.3", // Any version 1.2.3 or newer, up to but excluding 2.0.0
                "optional": true // (Optional) if this dependency is not required for functionality, default is false if unspecified.
            }
        },
        "conflicts": {
            "com.example.ExampleMod2": {
                "version": "*" // All versions of 'ExampleMod2' are treated as conflicting with this mod version
            }
        },
...
    }
}
...
```

## Create a Pull Request
* Commit your changes and Push to your forked repo
* On GitHub, go to your forked repository and click on "Contribute" and then "Open Pull Request"	
* Select the branch with your changes if it isn't already selected and create the pull request.

Addition information can be found in the [Github docs on Pull Requests](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request)
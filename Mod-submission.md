# How to make a submission to the manifest

## Prerequisites

You will need git or a GUI Client for it, check the [git website](https://git-scm.com/downloads/guis) for a list

### Fork the Repo
* Go to the GitHub repository.
* Click on the [Fork](https://github.com/resonite-modding-group/resonite-mod-manifest/fork) button in the top right corner.

### Clone Your Fork
* Open your forked repository on GitHub.
* Click on the "Code" button and copy the repository URL.

![Image of the Clone code window in github](https://github.com/resonite-modding-group/resonite-mod-manifest/assets/7883807/dd60188e-92b6-42a6-be85-16905848ad78)

* Use this URL to clone the repo locally with either git or a GUI Client of your choice
  * With git, in a terminal navigate to the location you'd where you want the cloned directory.
    * `git clone https://github.com/YOUR-USERNAME/YOUR-FORKED-REPOSITORY.git`
  * If you are using a GUI, client this step may vary:
  * In [Github Desktop](https://desktop.github.com/) and [Fork](https://git-fork.com/) as examples, this is under `File > Clone...`<br>
  ![github desktop](https://github.com/resonite-modding-group/resonite-mod-manifest/assets/7883807/7856e5b1-9be6-4663-abec-bb4f4c904fc1)
  ![git-fork](https://github.com/resonite-modding-group/resonite-mod-manifest/assets/7883807/a6b6cf0b-f12e-4707-bb9f-53da360d1558)

Addition information can be found in the [Github docs on Cloning](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository)

### Creating your Author Folder
* Duplicate the 'com.example' Folder
* Rename the new copy to match your 'author id', this is typically a [reverse domain name](https://en.wikipedia.org/wiki/Reverse_domain_name_notation)
  * If you don't own a domain, you can use your github username here as well
  * This should prefix harmony ids inside of your mod, example: `new Harmony("com.example.ExampleMod")`
* Inside this folder will be an `author.json`. Note comments provided below aren't valid in json and will need to be excluded
```json5
{
	"author": {
		"AuthorName": { //Replace 'AuthorName' with your display name
			"url": "https://github.com/resonite-modding-group", //Replace with a link to your github or author page
		}
	}
}
```

### Creating Mod Entries

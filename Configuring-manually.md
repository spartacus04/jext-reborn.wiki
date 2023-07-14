## Adding custom discs

If you don't want to use the website to generate the resource pack, you can create the resourcepack and discs.json yourself.

First of all create a directory where we will store the pack, then create a pack.mcmeta file.

the file should contain the following:


    {
        "pack": {

            "pack_format": 15,

            "description": "Your description"

        }
    }

Then create an `assets` folder, and inside that folder create a `minecraft` folder, and finally a `sounds.json` file
The file should contain the following.

    {
        "music_disc.musicdiscname: {
            "sounds": [
                {
                    "name": "records/musicdiscname",
                    "stream": true
                }
            ]
        },

        "music_disc.musicdiscname2: {
            "sounds": [
                {
                    "name": "records/musicdiscname2",
                    "stream": true
                }
            ]
        },
    }

This example is to add two discs.

Your file structure should now look like this:

```
Resource pack
└───pack.mcmeta
└───assets
    └───minecraft
        └───sounds.json
```

### Adding custom music

To add the sounds create a new directory `sounds` in the `assets/minecraft` and a `records` directory inside the sounds one.

In the records directory put your music files in a `.ogg` format, using the names that you used in the `sounds.json` file.

example:

```
Resource pack
└───pack.mcmeta
└───assets
    └───minecraft
        └───sounds.json
        │
        └───sounds
            └───records
                └───musicdiscname.ogg
                └───musicdiscname2.ogg
```

### Creating custom model data
To add custom textures create the new directories `models/item` inside the directories `assets/minecraft`.

Inside create a file `music_disc_11.json` (this won't override the disc 11) and write in the file the following:

(if you don't want to add custom textures just skip the model entry in each disc)

    {
        "parent": "item/generated",
        "textures": {
            "layer0": "item/music_disc_11"
        },
        "overrides": [
            {
                "predicate": {
                    "custom_model_data": 1
                },
                "model": "item/music_disc_musicdiscname"
            },
            {
                "predicate": {
                    "custom_model_data": 2
                },
                "model": "item/music_disc_musicdiscname2"
            }
        ]
    }

Keep in mind each's music disc custom model data value and model value.

### Adding custom textures (optional)

In the same directory, for each disc create a file called `"model".json` where "model" is the model value of the disc.

Each file should contain this:
``
    {
        "parent": "item/generated",
        "textures": {
            "layer0": "{model}"
        }
    }

where `{model}` is the model value of the disc.

Now create the directories `textures/item` inside the `assets/minecraft` directories and add the discs textures. Each texture should have the model value as a name and png as the format.

Your resource pack structure should look like this now:

```
Resource pack
└───pack.mcmeta
└───assets
    └───minecraft
        └───sounds.json
        |
        └───models
        |   └───item
        |       └───music_disc_11.json
        |       └───music_disc_musicdiscname.json
        |       └───music_disc_musicdiscname2.json
        │
        └───sounds
        |   └───records
        |       └───musicdiscname.ogg
        |       └───musicdiscname2.ogg
        └───textures
            └───item
                └───music_disc_musicdiscname.png
                └───music_disc_musicdiscname2.png
```

## Adding custom disc fragments

### Creating custom model data
To add custom textures create the new directories `models/item` inside the directories `assets/minecraft`.

Inside create a file `disc_fragment_5.json`  and write in the file the following:

(if you don't want to add custom textures just skip the model entry in each disc)

    {
        "parent": "item/generated",
        "textures": {
            "layer0": "item/disc_fragment_5"
        },
        "overrides": [
            {
                "predicate": {
                    "custom_model_data": 1
                },
                "model": "item/fragment_namespace"
            },
            {
                "predicate": {
                    "custom_model_data": 2
                },
                "model": "item/fragment_namespace2"
            }
        ]
    }

Every fragment custom model data should be the same for the corresponding disc in `music_disc_11.json` 

### Adding custom textures (optional)

In the same directory, for each disc create a file called `"model".json` where "model" is the model value of the fragment.

Each file should contain this:
``
    {
        "parent": "item/generated",
        "textures": {
            "layer0": "{model}"
        }
    }

where `{model}` is the model value of the disc.

Now create the directories `textures/item` inside the `assets/minecraft` directories and add the discs textures. Each texture should have the model value as a name and png as the format.

Your resource pack structure should look like this now:
```
Resource pack
└───pack.mcmeta
└───assets
    └───minecraft
        └───sounds.json
        |
        └───models
        |   └───item
        |       └───music_disc_11.json
        |       └───disc_fragment_5.json
        |       └───music_disc_musicdiscname.json
        |       └───music_disc_musicdiscname2.json
        |       └───fragment_namespace.json
        |       └───fragment_namespace2.json
        │
        └───sounds
        |   └───records
        |       └───musicdiscname.ogg
        |       └───musicdiscname2.ogg
        └───textures
            └───item
                └───music_disc_musicdiscname.png
                └───music_disc_musicdiscname2.png
		└───fragment_namespace.json
		└───fragment_namespace2.json
```
### Creating the resource pack

Now zip the contents of the resource pack.

#### Windows

Select the `pack.mcmeta` file and the `assets` directory and select "send to > compressed directory".

#### MacOS

Select the `pack.mcmeta` file and the `assets` directory and select "compress this files"

#### Linux

If you use Linux you probably already know how to zip files.

### Creating `discs.json`

`discs.json` is a file used by the plugin to recognize and add custom discs.

the file should be created in the plugin data folder.

The file should contain the following

    [
        {
            "title": "Disc name",
            "author": "disc author",
            // duration of the disc file in seconds
            "duration": 100,
            // disc name in sounds.json, example: 
            "disc-namespace": "music_disc.musicdiscname",
            // model data of the disc
            "model-data": 1,
            // true if allows creeper drops, false otherwise
            "creeper-drop": true,
            "lores": [
                "lore added by disc",
                "each entry is a new line"
            ],
            // loottables in which the disc can be found
            "loot-tables": [
                "chests/ancient_city"
            ],
            // loottables in which the disc fragments can be found
            "fragment-loot-tables": [
                "chests/ancient_city"
            ]
        },
        {
            "title": "disc 2",
            "author": "author of disc 2",
            "duration": 50,
            "disc-namespace": "music_disc.musicdiscname2",
            "model-data": 2,
            "creeper-drop": true,
            "lores": [],
            "loot-tables": [],
            "fragment-loot-tables": []
        }
    ]
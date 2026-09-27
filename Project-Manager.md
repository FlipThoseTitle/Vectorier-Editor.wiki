# Project Manager

The **Project Manager** is where you manage the custom projects used by Vectorier. Instead of putting textures, animations, XML files, sounds, and other mod files into the game's folders by hand, you can keep them together inside a project and manage them from one place. 

This allows you to easily apply to Snail Runner, and publish them as a mod for other people to download.

<img width="536.4" height="547.2" alt="Project Manager Interface" src="https://github.com/user-attachments/assets/fa454a6b-0341-418e-9694-0c7832e0d522" />

## Opening the Project Manager

Open the Unity menu bar and select:

> **`Vectorier` > `Manage Project...`**

<img width="265" height="220" alt="Project Manager MenuItem" src="https://github.com/user-attachments/assets/fd71b8de-78bd-4551-8ccb-7869e1670835" />


The Project Manager is split into two sides:

- The **Project List** on the left shows all available projects.
- The **Project Details** panel on the right shows information and actions for the selected project.

<img width="438.4" height="444.8" alt="Project Manager's Layout" src="https://github.com/user-attachments/assets/7888f21e-b5b0-4079-9f94-29fc20e6286e" />

When no project is selected, the right side will simply ask you to select one.

## Managing Projects

### Create a project

> **Click the `+` button above the project list.**

Vectorier creates a new project using the included project template. If a project with the same default name already exists, Vectorier will create another name automatically.   
Once the project has been created, it will appear in the project list and be selected automatically.

**NOTE: `VECTOR` PROJECT COMES BY DEFAULT, IT IS RECOMMENDED TO DUPLICATE `VECTOR` PROJECT AND EDIT IT, INSTEAD OF CREATING A NEW ONE ENTIRELY.**

<img width="264" height="306" alt="Creating a project in Project Manager" src="https://github.com/user-attachments/assets/6843c88b-b634-43e5-ac7a-8f948687cc46" />

### Duplicate a project

> **Select a project and click `D`.**

You will be asked to confirm the duplication. The entire project is copied, including its imported assets and settings.

The new project will normally be named something like:

`My Project (Copy)`

<img width="493" height="347" alt="Duplicating a project in Project Manager" src="https://github.com/user-attachments/assets/31594dec-9a95-487e-8ac7-aefa41d528c2" />

### Delete a project

> **Select a project and click `-`.**

You will be asked to confirm before the project is deleted. Deleting a project also removes the project's textures from your image folder.

The built-in **`Vector`** project cannot be deleted.

<img width="455" height="356" alt="Deleting a project in Project Manager" src="https://github.com/user-attachments/assets/212571b3-1c6a-4cdc-8bf5-35b72011523e" />

### Rename a project

> **Select a project and edit the Name field on the right side.**

You cannot set it to these two names: `Vector` and `Editor`.

<img width="413.7" height="298.2" alt="Renaming a project in Project Manager" src="https://github.com/user-attachments/assets/0e0a4809-1377-4eb0-a04c-9f27bf570211" />

### Project description

The **Description** field can be used to write a short description of what the project is for.

<img width="465.6" height="364.8" alt="Writing a description for a project in Project Manager" src="https://github.com/user-attachments/assets/48f9dcaa-da03-4f71-a302-633fa3409377" />

### Project thumbnail

> **Click the large image at the top of the project details panel to choose a new thumbnail.**

Supported image formats are:

- `.png`
- `.jpg`
- `.jpeg`

The image is displayed in a 16:9 area.

<img width="593" height="322" alt="Setting Project Thumbnail in Project Manager" src="https://github.com/user-attachments/assets/988fb1b0-6464-4148-99f0-15a893bb3012" />

## Editing a Project

> **Select a project and click Edit Project.**

This opens the project editor, where the different parts of the project are separated into categories.

<img width="574" height="498" alt="Edit Project" src="https://github.com/user-attachments/assets/4ec36daf-5cd1-4892-8785-f66005e721c9" />

The available categories are:

- **Textures**   
For importing custom textures, or managing textures.
- **Animations**   
For importing a custom Moves file, and a custom Animations file.
- **Locations**   
For managing locations and level in the games, such as adding a new location, or adding a new levels.
- **Tricks**   
For adding tricks into the game's shop.
- **Gears**   
For adding gears into the game's shop.
- **Models**   
For adding custom models into the game, such as skins or character.
- **Musics**   
For adding custom music into the game.
- **Sounds**   
For adding custom sounds into the game.
- **Videos**   
For adding Videos into the game, this also allows you to play videos for the beginning / end of the levels.
- **XML Files**   
For adding XML files into the game.

<img width="255.2" height="434.4" alt="Project Manager Edit Project" src="https://github.com/user-attachments/assets/975cef78-ccd7-4cf9-84f7-63040249a76a" />

## Textures

The **Textures** window is used for custom textures and animated textures.

You can add textures in two ways:

1. Click **Import Textures** and select an image.
2. Drag files or a folder directly into the Textures window.

Supported image formats are:

- `.png`
- `.jpg`
- `.jpeg`

When a folder is dropped into the window, Vectorier searches through that folder and its subfolders for supported image files.

<img width="429.6" height="575.2" alt="Project Manager Textures" src="https://github.com/user-attachments/assets/99780b2a-459b-4b9c-a278-d967f552acd1" />

### Animated textures

Vectorier can also recognize animated textures automatically.

If an imported image has a matching `.plist` file beside it, Vectorier treats it as an animated texture and keeps the texture and its `.plist` together.

For example:

```text
my_animation.png
my_animation.plist
```

You do not need to select the `.plist` separately when importing. It will be included automatically.

### Searching and selecting textures

Use the **Search** box to find a texture by name.

You can select multiple textures with `Ctrl`/`Cmd` click or `Shift` click, then delete them together.

The **`-`** button deletes the selected textures. The **`C`** button clears the project's imported textures. Built-in textures that are protected by Vectorier cannot be removed.

### Dragging a texture into the Scene

The texture entries in the Textures window can be dragged out of the list.

This is useful when working with the Unity Scene view: select the texture you want and drag it into the Scene like you would with a normal Unity texture/sprite.

<img width="472.8" height="441.6" alt="Dragging Textures" src="https://github.com/user-attachments/assets/0551e7e9-bd6d-45bd-9b5e-4e95249815ed" />

## Animations

The **Animations** window handles the animation files used by Vector.

It has two separate parts: the animation data itself and the Moves XML.

<img width="362" height="556" alt="image" src="https://github.com/user-attachments/assets/b8f3c160-b40c-4317-b90e-51d83bc45823" />

### Adding animation files

Click **Import Animations** and choose an animation file.

Supported animation files are:

- `.bin`
- `.bytes`

You can also drag individual files or a folder into the window. Folders are searched for `.bin` and `.bytes` files.

### Adding custom moves

Click **Import Moves XML** and select the Moves XML file you want to use.

Once imported, the selected Moves file is shown next to **Moves:** in the Animations window.

<img width="397" height="105" alt="image" src="https://github.com/user-attachments/assets/feebf372-d5c9-42bc-86e1-565a6ba1f867" />

### Removing animations

Select one or more animation files and use **`-`** to remove them.

The **`C`** button clears the imported animation files.

## Locations

The **Locations** window is used to create and configure locations and their levels.

Click **`+`** to create a new location. A new location is created with a default name that you can change later.

Each location can be configured with:

- A thumbnail image
- A location name
- **Classic Mode** settings
- **Hunter Mode** settings
- Its level list

<img width="418.2" height="450.6" alt="Locations" src="https://github.com/user-attachments/assets/b1fd6d0a-d143-41c1-bfad-f87272cfa674" />

### Location thumbnail

Click the large thumbnail area to choose the location image.

The resolution is **`1329x512`**

Supported image formats are `.png`, `.jpg`, and `.jpeg`.

### Location name

Use **Location Name** to set the name of the location.

### Classic Mode and Hunter Mode

Each mode has its own settings for:

- **Unlock Price**   
The price for buying this locations.
- **Stars Required**   
How many stars until this location is unlocked.
- **Subject**   
Stars required from this location or levels. For example, this location required 3 stars from level 1-11.
- **Subject Name**   
Name of the location or levels for the star requirement.

### Location order

The `▲` and `▼` buttons next to each location move it up or down in the list.

This is used to you can change the order in which locations appear.

### Editing levels

Click **Edit Levels** on a location to open its level editor.

<img width="482.3" height="95.9" alt="image" src="https://github.com/user-attachments/assets/509d1feb-3361-4340-95a1-a7a076594f73" />

### Levels Mode Selection

Level usually has two mode, being `Story` and `Bonus`. You can decide which mode to edit.

<img width="255" height="271" alt="image" src="https://github.com/user-attachments/assets/59d08716-7cd4-4846-acd5-6e10431f66b1" />

### Levels

Level has many configuration that allows you to edit. We will be going over all of the options shown in the Project Manager.

<img width="485.1" height="700" alt="Locations" src="https://github.com/user-attachments/assets/423d9e68-a6ea-4120-b127-8ac30cd3492a" />

### Levels Thumbnail

You can click on the Thumbnail to change its images.   
The resolution is **`512x340`**

<img width="412.2" height="266.4" alt="Levels Thumbnail" src="https://github.com/user-attachments/assets/bb920283-7898-4118-8412-815a2ad79b37" />

### Level XML Path

Level XML path is the level file. You can choose to browse for external file, or you can also export the current scene into an XML.

### Level Display Name

This is the Display name of the level, you can set it to anything. Example: **`"Escape From Downtown"`**.

### Level Configuration

There are configuration that you can set for your levels:

- **Unlock Price**    
The price for buying this levels.
- **Stars Required**   
How many stars until this levels is unlocked.
- **Subject**   
Stars required from this location or levels. For example, this location required 3 stars from level 1-11.
- **Subject Name**   
Name of the location or levels for the stars requirement.
- **Tricks**   
This allows users to add the trick that will be used in the levels. This should show up on the trick buying menu before the player enters the level.

### Level Stars Template

You can configure how the player will earn a 3 stars for that levels. There are 3 options

- **Completed**   
The player has completed this level.
- **Bonuses**   
The player has collected all of the bonuses.
- **Tricks**   
The player has performed all tricks.

<img width="335" height="117" alt="Level Stars" src="https://github.com/user-attachments/assets/3f757e2c-797a-43a5-89be-ec20c230ed46" />

### Level Rewards Template

You can configure how much coins the player will get when they completed the level, there are 3 options:

- **1 Star Coins**   
How much coins the player earns if they get 1 star.
- **2 Star Coins**   
How much coins the player earns if they get 2 star.
- **3 Star Coins**   
How much coins the player earns if they get 3 star.

<img width="345" height="123" alt="Level Rewards" src="https://github.com/user-attachments/assets/f49c0bbd-9d41-46a8-ad80-fb946967dbab" />

### Level Videos

You can decide if this level will player a video, at the beginning or at the end of the levels. This can be seen in the final Techpark levels.

<img width="240" height="83" alt="Level Videos" src="https://github.com/user-attachments/assets/3c998b78-157a-4bee-b399-ff66ecbfb940" />

## Tricks

The **Tricks** window is used to add and configure custom tricks.

Click **`+`** to create a new trick.

Each trick has:

- **Trick Name**
- **Display Name**
- **Price**
- **Shop Image**
- **Track Image**

<img width="322.4" height="480.8" alt="Tricks" src="https://github.com/user-attachments/assets/dffcb008-4c35-46c9-8981-4c3ad9c452a2" />

### Trick Name

This is the internal name used by the project.

### Display Name

This is the name shown to the player. It can be anything you want. Example: "Cool Exploding Jump"

### Price

Set the in-game price for the trick.

### Shop Image and Track Image

Click the image area to choose an image file.

<img width="399" height="370" alt="image" src="https://github.com/user-attachments/assets/b1eb8a49-9cab-44db-b686-03ba4f2fd4dd" />

Supported formats are `.png`, `.jpg`, and `.jpeg`.

The **Shop Image** is used for the shop, and **Track Image** is the image that will be shown inside the game.   
The Shop Image resolution is **`256x226`**, and Track Image resolution is **`117x117`**

## Gears

The **Gears** window is used for clothing and skins.

Click **`+`** to add a gear. Vectorier will ask you to select a **Model XML** file.

The gear entry contains:

- **Model XML**
- **Gear Name**
- **Display Name**
- **Price**
- **Shop Image**

<img width="397" height="488" alt="Gears" src="https://github.com/user-attachments/assets/12c68fc8-f2ce-441c-8bf2-a96498be7742" />

### Model XML

The Model XML is the model file for the gear. When adding a gear, select the XML file that belongs to that item.

### Gear Name and Display Name

**Gear Name** is the internal name of the item.

**Display Name** is the name used when the item is shown to the player. It can be anything, for example: **`"My Awesome Gear"`**

### Shop Image

Click the image area to select a `.png`, `.jpg`, or `.jpeg` image for the gear.

Resolution is **`256x226`**

<img width="395" height="273" alt="image" src="https://github.com/user-attachments/assets/230d707c-bc1c-4356-a28c-14f2a5059fe2" />

## Models

The **Models** window is a simple manager for model XML files.

Click **Import Models** to select an XML file, or drag an XML file or folder into the window.

Folders will be searched for `.xml` files.

The **`-`** button deletes selected models, while **`C`** clears the imported models. Some built-in models are protected and cannot be deleted.

Unlike Gears, the Models window is mainly for managing the model files themselves.

<img width="398" height="606" alt="image" src="https://github.com/user-attachments/assets/c0ed3f5d-2e22-45e1-99c2-a1d3dbd991d2" />

## Musics

The **Musics** window is used for every musics in the game.

Click **Import Music** or drag music files or a folder into the window.

Supported formats are:

- `.mp3`
- `.wav`

Use **`-`** to delete selected music files and **`C`** to clear imported music. The built-in `menu` music cannot be deleted.

<img width="401" height="606" alt="Musics" src="https://github.com/user-attachments/assets/377732c0-b05e-44f0-9a58-d4eda7995e21" />

## Sounds

The **Sounds** window is similar to Musics, but is for sound effects.

Click **Import Sounds** or drag `.wav` files or a folder into the window.

Use **`-`** to delete selected sounds and **`C`** to clear imported sounds.

Some built-in game sounds are protected and cannot be deleted.

<img width="395" height="604" alt="Sounds" src="https://github.com/user-attachments/assets/2cff0f46-d2b6-4d4c-9dca-3bb5c70ecef2" />

## Videos

The **Videos** window is used for video files.

Click **Import Videos** or drag `.mp4` files or a folder into the window.

Use **`-`** to delete selected videos and **`C`** to clear imported videos.

The built-in `intro` video is protected and cannot be deleted.

<img width="395" height="605" alt="image" src="https://github.com/user-attachments/assets/b52d42b8-ea1c-4535-a60d-33d508f25fae" />

## XML Files

The **XML Files** window is for XML files, you generally do not need to mess around with this, unless you wanted to manage XML Files.

Click **Import XML Files** or drag `.xml` files or a folder into the window.

Use **`-`** to remove selected XML files and **`C`** to clear them.

The built-in **`TriggerTemplates.xml`** file is protected and cannot be deleted.

<img width="398" height="608" alt="image" src="https://github.com/user-attachments/assets/b2f67b58-805c-4f96-ba0d-e4adfbe653dc" />

## Applying a Project to Snail Runner

This is used if you wanted to apply everything into Snail Runner.

After selecting a project in the main Project Manager, click **Apply to Snail Runner**.

Vectorier will ask for confirmation before applying the project.

<img width="501.3" height="494.1" alt="image" src="https://github.com/user-attachments/assets/9219f9c1-c2dd-49ca-83f8-ad5a58f4b131" />

## Publishing a Project as a Mod

If you're ready, you can publish your project as a mod for other people to download. This will package everything into a neat folder with install instruction, so you don't have to write it on your own.

Click **Publish as Mod...** from the main Project Manager.

<img width="527" height="343" alt="image" src="https://github.com/user-attachments/assets/df95b18a-cd15-4d00-8d52-0b9e663369cb" />

The Publish window will open up, and provide you with 3 settings:

<img width="444" height="603" alt="image" src="https://github.com/user-attachments/assets/29d383f4-38f7-41d6-a7bb-ebd85a2b2a03" />

### Location

Choose the folder where the published project should be saved at.

Vectorier creates a folder using the project name inside the selected destination.

<img width="199" height="183" alt="image" src="https://github.com/user-attachments/assets/65ca4678-e5c8-4f69-b2a0-b9a2b0409d86" />

### Game Version

Choose one of:

- **Steam**   
Publish only for Steam
- **Unity**   
Publish only for Unity
- **Steam and Unity**   
Publish for Both.

### Fast Build

**Fast Build is for the Steam publishing process only.** This will make the publishing faster, but can result in a larger final build.

Vectorier then prepares the project in the selected location.

## Sharing Mods

After publishing, you should now have a folder with the same name as your projects in the location that you've selected.

The folders should have the following content, the image is using `Steam and Unity` option:

<img width="657" height="199" alt="image" src="https://github.com/user-attachments/assets/b1fa8be1-bda0-4f03-912d-089703070e15" />

You can now zip the folder and release it anywhere you want.

# Basic Setup

After installing the Vectorier Editor project, there are a few settings you should configure before starting to create your own levels.

This page covers the basic setup recommended for using Vectorier Editor.

<img width="768" height="411" alt="Basic Setup Introduction" src="https://github.com/user-attachments/assets/ec0bb0c5-e3cb-4a9c-bd0d-abd48ad82f90" />

## 1. Getting Familiar with the Unity Editor

Vectorier Editor is built around the Unity Editor, so having a basic understanding of Unity's interface will make it much easier to use.

You do not need to learn every feature of Unity before using Vectorier Editor. For this project, you mainly need to understand how to navigate the Scene view, use the Hierarchy and Inspector, and work with GameObjects.

For a general introduction to the Unity Editor, we recommend following a Unity beginner tutorial:

Unity Tutorial Videos:   
- [Unity Tutorial in 100 Seconds by Fireship](https://www.youtube.com/watch?v=iqlH4okiQqg)
- [Unity Tutorial in 10 Minutes by Unitea](https://www.youtube.com/watch?v=RzP9f-aZFjI)

<img width="524" height="381" alt="Unity Interface Introduction" src="https://github.com/user-attachments/assets/704a1752-dd65-4629-b90d-108c88833e37" />

> You can skip the section above if you are already familiar with the Unity Editor.

## 2. Configure Scene Preferences

Vectorier Editor was made with a custom editor theme in mind to reassemble the original editor by Nekki, which mostly consists of white background and a green selection outline. You can skip this if you don't care about custom theme, and wish to use the default theme of Unity.

**These settings are optional, but changing them is recommended.**

1. Open the Unitypreferences from:   
**Edit → Preferences → Colors**   
<img width="242" height="368" alt="image" src="https://github.com/user-attachments/assets/aaf3ba6d-491c-48cc-be6a-0921e5a9841a" />

2. Adjust the following colors:   
- `Background` to `F8F8F8`
- `Background for Prefabs` to `F8F8F8`
- `Selected Children Outline` to `59E600`, and set Alpha to `60`
- `Selected Outline` to `59E600`, and set Alpha to `0`

<img width="535" height="421" alt="Colors" src="https://github.com/user-attachments/assets/44a0f8cf-cb3a-448b-9313-9e5c2ff0fd42" />

### Background & Background Prefab

Controls the background color of the Vectorier scene.

<img width="550" height="279" alt="Background Colors" src="https://github.com/user-attachments/assets/8d25855d-852c-4568-9f10-f873165f1e88" />

### Selected Outline Children

Controls the outline color of child objects when their parent is selected.

<img width="314" height="220" alt="Selected Outline Children Color" src="https://github.com/user-attachments/assets/29eb105f-0906-446b-9a20-fa563edbd040" />

### Selected Outline

Controls the outline color of the currently selected object.

<img width="265" height="171" alt="Selected Outline Colors" src="https://github.com/user-attachments/assets/a1487056-fae9-47ab-9146-03e3c2d88f3c" />

---

## 3. Organize the Unity Editor Layout

After configuring the colors, it is recommended to arrange the Unity Editor layout so that the Vectorier are easier to use.   
This should be your default layout before setting everything up:

<img width="960" height="515" alt="Unity Editor Layout Default" src="https://github.com/user-attachments/assets/24422838-4022-415d-8461-a9f7154573af" />

You can drag Unity windows and panels to different locations by dragging their tabs.   
For example, you may want to place commonly used windows closer to the Hierarchy or Inspector.   
The goal is simply to create a layout that keeps the tools you use most often within easy reach.   
Here's the recommended setup:

1. Drag the toolbar from the top right and put it on top of the Scene View.

2. Open `Vectorier` Tab on the top and select `Export`, `Import` and `Play Level`, then put these beside the Hierarchy on the left.

3. Open `Vectorier` Tab and inside the tools, select `Move Visualizer`, and `Hide Tags`, then put these beside the Inspector on the right.

4. Repeat steps 4, select `Dynamic Editor` and put it beside the Console on the Project Window below.

**There is no required layout, so use whichever arrangement feels most comfortable.**

---

## 4. Configure the Scene Grid

The Unity Scene view displays a grid that can be useful when positioning objects. However, Vectorier does not require the grid to be visible during normal use.

To make the Scene view less cluttered, you can disable the grid.

In the Scene view, open the **Grid and Snap** settings and disable the grid display.

You can enable it again whenever you need it for positioning or alignment.

---

## 5. Configure Snap Settings

Snap settings control how objects move when using the scene tools.

For Vectorier, the recommended snap value depends on how precisely you want to position objects.

### Position Snap

A value of **1** is recommended when working with normal object placement.

This provides a simple one-unit grid for positioning objects while still allowing reasonable precision.

### Fine Positioning

A value of **5** may be more convenient when working with larger objects or layouts where very small movements are unnecessary.

Choose the value that best matches the scale of your project.

> The recommended values are **1** or **5**. You can change them at any time depending on what you are currently working on.

---

## Finished

Once you have configured the Unity layout, scene colors, grid visibility, and snap settings, the project is ready for normal Vectorier Editor use.

You can now continue to the documentation for the specific tools and features you want to use.
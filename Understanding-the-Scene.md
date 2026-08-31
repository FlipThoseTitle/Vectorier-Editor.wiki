# Template Scenes

Vectorier Editor includes a few example scenes to help you get started with creating your own levels.

These scenes are located in the **Scene** folder in the Unity Project window. They are provided as references and templates, so you can either use them directly or study them when creating your own scene.

There are currently two scenes available:

- **EmptyScene**
- **LevelTemplate**

---

## EmptyScene

**EmptyScene** is a minimal scene template intended to be used as the starting point for a new level.

It contains the basic GameObjects required for a scene:

- `Camera`
- `DefaultSpawn`

These objects are required for every level, so starting from **EmptyScene** gives you a clean scene with the minimum setup already in place.

You are free to add everything else you need for your level on top of this scene.

> The purpose of this page is only to introduce the provided scenes. The role and functionality of `Camera` and `DefaultSpawn` will be explained in a later page.

---

## LevelTemplate

**LevelTemplate** is a complete, short example level built using Vectorier Editor.

Unlike **EmptyScene**, this scene is not intended to be a minimum starting point. Instead, it is provided as something you can **study and use as a reference** when building your own levels.

The level demonstrates how a scene can be organized, including:

- How GameObjects can be arranged in the Hierarchy
- How different parts of a level can be grouped
- How objects can be named and sorted
- How a finished level can be structured for easier development
- Examples of how different elements can be set up together

You can open this scene and look through its Hierarchy to see how everything has been organized.

### Why organize the Hierarchy?

There is no requirement that every level must follow the exact same hierarchy as **LevelTemplate**.

You could technically put everything directly into one large collection of GameObjects and still make a working level.

However, as a project becomes larger, keeping everything organized makes it much easier to:

- Find objects
- Understand what each part of the level is doing
- Locate problems
- Make changes later
- Continue development without the scene becoming difficult to manage

Think of **LevelTemplate** as an example of a clean and manageable way to structure a level, rather than a strict rule that must be followed.

---

## Using the Templates

You can use the provided scenes in different ways depending on what you are trying to do.

### Starting From Scratch

Use **EmptyScene** when you want to create your own level from the ground up.

It provides the minimum required setup while leaving the rest of the scene empty for you to build.

### Studying an Example

Use **LevelTemplate** when you want to understand how a completed level can be structured.

You can open the scene, expand its Hierarchy, and examine how the different parts of the level have been organized.

You do not need to copy the structure exactly. Use it as a reference and adapt the organization to your own project.

---

## What's Next?

This page is only an introduction to the provided template scenes.

It does **not** explain what each GameObject, component, or object type does. Those details will be covered in the following pages, where the different parts of a Vectorier level will be explained in more detail.
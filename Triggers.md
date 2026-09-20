# Triggers

Triggers are an essential part of Vector The Game, because they are used for many core game mechanics, such as playing sounds, respawning a character model, controlling the camera, and reacting to player or model actions. This section introduces the main trigger elements and explains how they are generally written and used in a level XML.

## 1. Trigger Structure Overview

A standard trigger is wrapped in a `<Content>` block containing two main parts:

1. `<Init>` : Sets the trigger's initial variables and state.
2. `<Loop>` : Contains the logic that reacts to events and performs actions.

A trigger can contain multiple `<Loop>` blocks. The `Name` attribute is optional, so a loop does not have to be named when it is not necessary.

### Trigger XML Preview:

```xml
<Content>
  <Init>
    <SetVariable Name="$AI" Value="-1"/>
    <SetVariable Name="$Active" Value="1"/>
    <SetVariable Name="$Node" Value="COM"/>
    <SetVariable Name="Flag1" Value="0"/>
  </Init>
  <Loop Name="MyLoop">
    <Events>
	  ...
	</Events>
    <Conditions>
	  ...
	</Conditions>
    <Actions>
	  ...
	</Actions>
  </Loop>
</Content>
```

`TriggerTemplates.xml` contains reusable trigger templates and loops that the game can load and use as part of the trigger system. The same general structure is then used when writing an actual trigger in a level XML. For example, a level trigger may use an event template inside its `<Events>` block and provide its own action.

## 2. The `<Init>` Block

The `<Init>` block is used to define the initial state of a trigger before its loops begin responding to events.

When a trigger uses variables, those variables are normally declared here with `<SetVariable>`. This includes the standard trigger variables as well as any custom variables required by the trigger.

### Standard Trigger Variables

The following variables are commonly found in `<Init>`:

1. `$Active` : Controls whether the trigger is currently active. `1` means active, while `0` means inactive.
2. `$AI` : Defines which AI value the trigger is currently associated with. `-1` is used to allow any AI, while `0` and `1` are commonly used for the Player and Hunter. The value is not strictly limited to these numbers; a level can define other AI values as needed.
3. `$Node` : Defines the node used by the trigger for model detection, such as `COM` or another character node.
4. `Flag1` : A commonly included general-purpose variable. It is not a required gameplay variable in every trigger and is mostly present as part of the common trigger structure. Some templates do use it as internal state, such as the respawn templates.

Custom variables can also be declared here, for example:

```xml
<SetVariable Name="AnimationStartFrame" Value="1"/>
```

The important distinction is that `<Using>` entries seen inside `TriggerTemplates.xml` are part of the template definitions and are mainly used by the Nekki's Editor. For normal level trigger authoring, the variables that the trigger needs are declared in `<Init>`.

## 3. Variable Syntax & Usage

When variables defined in `<Init>` are referenced inside a loop, their names are commonly used with an underscore prefix.

### The `_` Prefix

For example, a variable defined as:

```xml
<SetVariable Name="$AI" Value="0"/>
```

is commonly referenced inside a loop as:

```text
_$AI
```

The same pattern is used for custom variables, such as `AnimationStartFrame` becoming `_AnimationStartFrame` when referenced later.

### Built-In Trigger Variables

Some variables are provided by the trigger system rather than being manually created by the user.

1. `$Model`: Refers to the model associated with the current trigger activation. It can be used to obtain the model name and can then be passed into model queries.
2. `$Key`: Represents the directional key associated with a key-press event.
3. `$ActionID`: Identifies the action ID associated with an activation and is used when triggers communicate with other loops through `<Activate>`.

### Read-Only Model Variables

Real-time model information can be retrieved through the `?getModel[ModelName].property` syntax. The current model can also be referenced dynamically, for example:

```text
?getModel[_$Model].
```

Common properties include:

1. `.direction`: Returns the model's facing direction, commonly `1` or `-1`.
2. `.isControlled`: Indicates whether the model is currently controlled by player input.
3. `.isCameraFollow`: Indicates whether the camera is currently following the model.
4. `.animationName`: Returns the current animation name.
5. `.animationFrame`: Returns the current animation frame.
6. `.condition`: Returns the current game condition, such as `Win`, `Loss`, or `Common`.

### Read-Only Node Variables

Node position can be retrieved by using `.getNode[NodeName]` and then specifying the coordinate type.

Available coordinate properties include:

1. `.localPositionX`
2. `.localPositionY`
3. `.worldPositionX`
4. `.worldPositionY`

Example:

```text
?getModel[Player].getNode[COM].worldPositionX
```

## 4. The `<Loop>` Block Components

A `<Loop>` contains a specific piece of trigger logic. It normally consists of an event, optional conditions, and actions.

The basic flow can be thought of as:

**Event → Conditions → Actions**

The event determines when the loop is evaluated, the conditions determine whether it is allowed to continue, and the actions determine what happens when the loop executes.

### 4.1 `<Events>`

Events define what causes a loop to activate. Commonly used events include:

1. `<Enter/>`: Activates when the model's trigger node enters the trigger area.
2. `<Exit/>`: Activates when the model leaves the trigger area.
3. `<Collision/>`: Used in much the same way as `<Enter/>` and is generally treated as an equivalent trigger event in normal trigger usage.
4. `<KeyPressed/>`: Activates when a key is pressed inside the trigger.
5. `<Timeout/>`: Activates when a timer set by `<SetTimer/>` reaches its end.
6. `<Activate/>`: Activates when another trigger loop sends an `<Activate ActionID="..."/>` call using the matching action ID.
7. `<ValueChange Value="..."/>`: Activates when the specified value changes.
8. `<OnShow/>`: Activates when the associated object or trigger becomes shown.
9. `<OnHide/>`: Activates when the associated object or trigger becomes hidden.

### 4.2 `<Conditions>`

Conditions act as a filter for a loop. An event can occur, but the actions only execute when the conditions are satisfied.

Common condition features include:

1. **Comparison:** `<Equal Value1="..." Value2="..."/>` checks whether two values are equal. Numeric comparisons such as `<Greater Value1="..." Value2="..."/>` can also be used.
2. **Logic operators:** Conditions can be grouped with `<Operator Type="And">` or `<Operator Type="Or">`.
3. **Negation:** Adding `Not="1"` inverts a condition, allowing the loop to run when the original condition is false.

Common values used by trigger conditions include:

1. `$Model`: Refers to the model associated with the current trigger activation.
2. `Model[ModelName]`: Refers to a specific model by name.
3. `ModelNode[ModelName, NodeName]`: Refers to a specific node belonging to a model.
4. `IsCameraOn[ModelName]`: Checks whether the camera is following the specified model.
5. `IsControlled[ModelName]`: Checks whether the specified model is currently receiving the main player input.

Other condition types may exist outside the templates shown here, so this list is not necessarily exhaustive.

### 4.3 `<Actions>`

Actions are the operations performed by the trigger after its event and conditions have been satisfied. They can affect models, animations, the camera, variables, and other parts of the game.

#### Model & Animation Actions

1. `<ForceAnimation>`: Forces a model into a specific animation. Common parameters include `Name`, `Model`, `Frame`, and `Reversed`.
2. `<ModelExecute>`: Executes an animation for a model or environment object using parameters such as `AnimName` and `AnimFrame`.
3. `<Kill Model="..."/>`: Kills the specified model.
4. `<Control Model="..." Switch="..."/>`: Turns model control on or off.
5. `<Press Key="..." Model="..."/>`: Makes a model perform a specified input, commonly used for automated movement.
6. `<Spawn Model="..." Spawn="..."/>`: Spawns a model at a specified spawn location.

#### System & Logic Actions

1. `<Wait Frames="..."/>`: Delays the next action by the specified number of frames.
2. `<SetVariable>` / `<AppendValue>`: Changes a variable during trigger execution.
3. `<Activate ActionID="..."/>`: Sends an activation signal to another loop that is listening for the specified action ID.
4. `<Execute/>`: Executes the behaviour associated with the trigger's environment object or interactive object.
5. `<EndGame>`: Ends the level with a result such as `Loss`, `Death`, or `Win`.
6. `<MessageOnScreen>`: Displays text on the screen using parameters such as text, color, duration, and transition styles.

#### Camera Actions

1. `<Camera Follow="..."/>`: Makes the camera follow the specified model.
2. `<Camera Zoom="..."/>`: Changes the camera zoom level.
3. `<Camera Smoothness="..."/>`: Changes the camera's smoothing behaviour.
4. `<Camera Stop="..."/>`: Stops camera following behaviour when enabled.

## 5. Referencing Templates

`TriggerTemplates.xml` contains reusable trigger templates and commonly used loops. These allow a trigger to reuse existing logic instead of defining every event, condition, and action manually.

The template system uses a `TemplateName.LoopName` format when referring to a specific loop inside a template.

For example:

```xml
<Loop Template="Respawn_OnScreen.Player" Name="Player" />
```

refers to the `Player` loop inside the `Respawn_OnScreen` template.

There are several ways templates can be used in triggers.

### 5.1 Full Template Reference

A complete trigger template can be referenced directly so that the template's predefined logic is used by the trigger.

```xml
<Template Name="TemplateName"/>
```

This is useful when the trigger is intended to use the template as a complete behaviour rather than selecting individual parts.

### 5.2 Loop-Level Reference

A specific loop can be referenced using:

```xml
<Loop Template="TemplateName.LoopName"/>
```

For example:

```xml
<Loop Template="Respawn_OnScreen.Player" />
```

This allows a trigger to use one particular loop without using every loop from the template.

### 5.3 Tag-Level Reference

A loop can also borrow an entire event, condition, or action block from another template loop:

```xml
<Events Template="FreqUsed.Enter" />
<Conditions Template="FreqUsed.TriggeredByPlayer" />
<Actions Template="..." />
```

This is useful when the trigger needs only one part of an existing template loop.

### 5.4 Block-Level Reference

Individual blocks can also be inserted inside an existing `<Events>`, `<Conditions>`, or `<Actions>` block.

For example:

```xml
<Events>
    <EventBlock Template="FreqUsed.Enter" />
</Events>
```

This allows template logic to be combined with custom logic inside the same block. `ConditionBlock` is also used in `TriggerTemplates.xml` to insert predefined conditions into a loop.

The important thing to remember when referring to a specific loop is the dot notation:

**`TemplateName.LoopName`**

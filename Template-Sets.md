# What Are Templates?
Glad you asked!

Templates are a powerful way to simplify placing down new markers to a single command for players, or to even automate the placement of certain actions like placing named blocks or naming entities.

Each template can be setuped individual with their own limits and permissions, this wiki will guide you through!

<br>
<br>

# Creating New Template
Let's start with creating a new template set. 
This is needed for all further actions.

You need to decide now if your new template should be restricted by a permission for everyone.
This will prevent all players without this permission to place new markers, editing **always** is restricted by a permission (later more).

- Command: `/btemplate create <name> <restricted>`
- Example: `/btemplate create villages false`
- Permission: `bmarker.command.templates`

This will create a new command for you, named after your entered name.

<br>
<br>

# Editing Template
The term `<id>` here is used for the template name you entered by creating the template.
You don't include the <> brackets!
So if your template is named `example`, `<id> = example`

Templates can be edited in many different ways, this wiki will go through then once by once.
All edit actions have the same permission.

- Permission: `bmarker.template.<id>-manage`
- Example: `bmarker.template.villages-manage`

## Editing Set
Changing the visual appearence of the set on each map.

- Command: `/<id> edit set <argument> <value>`
- Example: `/villages edit set label All Villages`

## Edit Maps
By default your template is available on all maps.
You can remove or add maps, this will live edit all sets and markers on BlueMap.

Removing all maps from a world will disable your template in this world completely.

- Command: `/<id> edit maps <add/remove> <map>`
- Example: `/villages edit maps remove world_nether`

## Edit Marker Templates
This is the big part.
To allow placing down any markers, your template needs template-markers to copy from.

Adding or editing will open a normal marker builder, but without position arguments and the option to use placeholders.

**Current Placeholders:**
- `%NAME%` ⇾ Player Name / Block Name / Entity Name

Editing an existing template-marker will update all already placed markers that are copied from this template.
Likewise, deleting a template-marker will delete all placed markers.

- Command: `/<id> edit markers <action>`
- Example: `/villages edit markers add-template poi`


<br>
<br>

# Place Markers
Every player now can place down copies of your templates with a single command.

If defined, players need the template permission to do so.
To edit markers from other players or go beyond the limit, they also need the bypass permission.

- Permission (if set): `bmarker.template.<id>`
- Bypass Permission: `bmarker.template.<id>-manage`

Placing new markers

- Command: `/<id> mark <template> <name>`
- Example: `/villages mark savanna-village first`

Removing them with their set name

- Command: `/<id> unmark <name>`
- Example: `/villages unmark first`




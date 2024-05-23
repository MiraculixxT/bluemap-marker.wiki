## Set Info
If the normal permission is granted, players can add new sets up to the defined limit per map.

They will **only** be able to place markers inside their own set and are only able to edit/delete their own sets, if the player lacks the bypass permission.

Read more about limits inside [here](https://github.com/MiraculixxT/bluemap-marker/wiki/settings)

## Creating Sets
Sets are needed for markers to exist. 
You can add sets on any BlueMap map you want.

|**IMPORTANT**|
|:-|
|BlueMap Maps must not be equal to your worlds!<br>Each world can has multiple maps if you set those up. <br>By default, each world has one BlueMap map.|

- Command: `/bmarker set-create [<map>]`
- Permission: `bmarker.command.sets`
- Bypass Permission: `bmarker.command.sets.others`

You can either use tab-complete to enter the map or leave it blank to get an overview of all your maps grouped by the world.
<img src="https://github.com/MiraculixxT/bluemap-marker/assets/82050017/f8a3579b-8dd0-412d-8862-5dec36bbd66b" width="30%">

## Set Builder
Now you entered the set builder.
Here you can just click on any option to change it or hover over it to see what it does.

Red values are needed to create a set, all others are optional.<br>
Press **BUILD** to apply all values and it should appear on your BlueMap! Empty...<br>
Read more about creating markers [here](https://github.com/MiraculixxT/bluemap-marker/wiki/creating-marker)<br>
<img src="https://github.com/MiraculixxT/bluemap-marker/assets/82050017/63953be8-663e-4c8b-9146-d109aa02cdb6" width="60%">

## Edit Sets
You can edit already placed sets without re-adding.

- Command: `/bmarker set-edit [<map>] [<set>]`
- Permission: `bmarker.command.sets`
- Bypass Permission: `bmarker.command.sets.others`

Same behavior like creating commands. Now you can also tab the set or use the overview.

## Delete Sets
Don't want your set anymore?<br>
You can delete it with a single command! But be aware!

**THIS WILL DELETE ALL MARKERS INSIDE**

- Command: `/bmarker set-delete [<map>] [<set>] true`
- Permission: `bmarker.command.sets`
- Bypass Permission: `bmarker.command.sets.others`

Same behavior like editing commands. 
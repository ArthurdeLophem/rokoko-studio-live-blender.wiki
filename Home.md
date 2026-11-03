We updated the ROKOKO plugin to work for our needs, adding retargeting with different posing rigs, auto smoothen/decimate animation slots, and legacy importer settings on drag and drop…

## Step 1: Importing (Unity → Blender)

When drag and dropping a rig we can select legacy so to import a rig and prepare the bone orientation from unity to blender as unity uses y-up, blender uses z up. we have a template set with right settings so you can just select that in the dropdown.

Make sure to import the models too. Some FBX rigs from unity don't include the models, which makes re-animating difficult. If models are included, you can skip all steps in 'Step 2: Retargeting'

## Step 2: Retargeting (Blender Rokoko, custom branch)

when imported both rigs (animation rig and model/mesh rig) ensure both are in same local space and same rotational space. Meaning both rigs should be in the same locations and facing the same axis. retargeting has difficulties when trying to assign same pose position to the new rig when both aren't in same pos/rot.

That out of the way, we can now select (in the retargeting rack of the rokoko plugin), the source rig being the animation rig we want to extract, and the target rig which is where we want our animation to be transfered to. when done press the button that just appeared. this will build a list of all corresponding bones. Then we can turn on/off some settings to ensure the retargeting process working fine.

- Turn off auto scale
- Turn on copy rest pose
- Clean animation is up to you if you want the baked keyframes to automatically be decimated
- Set use pose to "current"

You can then either save those settings for later usage or hit the retargeting button to continue. The mesh rig should now have inherited the animations from the source rig. There is a possibility where you should reset the parent of the rig to position: 0, it could be that it shifted the rig upwards, you can safely set the z value to 0. You can now see that both follow the same animations and that both rigs overlap. This means the retargeting process succeeded.

## Step 3: Animating

When trying to re-animate the baked animations the process can be quite tedious, therefore we recommend decimating each strip/bone action down so that we can see what's happening better. We now also get curves so we can add more or less easing. For positioning easier we recommend using the marionette tool which is a plugin that helps with auto posing and will make your life easier for key-framing.
If your rig did come with a mesh and you didn't have to retarget, you can also use the decimating animations functions to reduce total keyframe count.

## Step 4: Exporting

Before exporting we should bake the keyframes so that theres no issues when exporting to another software which doesn't support or translates curves well. Exporting a single rig can be done by adding a collection in the view layer and naming it 'export'. Then go back to the Rokoko plugin and find the exporter tab. it will automatically look for the export collection, and you'll be able to find the export settings. Theres an option for what gets exported, only rig or mesh or both. Hit export and you'll get the file browser asking you to where it should be exported to. In the unity filesystem look for the _new inside the animations folder, add a folder entry if  your scene doesnt have a folder yet. and include your fbx there. after importing turning into unity will auto detect the new packaged fbx, where you'll need to set the package to rig - humanoid. drag and drop the new rig in the outliner or drag and drop the animation into an override track onto the old rig in the outliner to see the changes.

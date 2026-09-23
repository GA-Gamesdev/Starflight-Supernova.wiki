<img width="958" height="555.5" alt="image" src="https://github.com/user-attachments/assets/fdca5d86-24a4-4275-8d6e-d460240517c8" />


### editor features
 ###### the game canvas
Where the Starflight project is rendered 

###### the sidebar
This is where your object, level, UI, code editor, and save and load are located

###### redream() buttons
The refresh project buttons, redream game refreshes the entire game, redream level refreshes the level that is selected IN EDITOR

### editor tabs
###### objects tab
The objects tab when opened, displays a list of objects in the level THAT IS OPEN IN EDITOR, this is also where you access the object creation tab.

###### object creation tab
This tab has options to create the: player, enemy, goal, ground, text, and blank objects. This tab is also where you will edit gravity values

###### levels tab
This tab is where you create and select levels. There are two types of levels, plat and top-down, this value can only be changed in the code editor. The color picker is for BG color, this can only be changed in the code editor as well.

###### UI tab
This tab is used to create UI objects, button and text (there is more UI objects coming soon). There is a visual creation tool in editor, but all changes and actions must be handled by the code editor.

###### code tab
This tab is where the code editor can be used, when making changes, hit save at the bottom to save the script to your CURRENT EDITOR SELECTED LEVEL. WARNING!!!! The code editor has an onStart() function when you make the level, anything outside of the onStart() functions will be looped during runtime.

###### save tab
This tab is where you will save and load projects. Your project will save as a .RDM file, this is the only file the app will take when you want to load your project.

###### what is a CURRENT EDITOR SELECTED LEVEL? 

This is what level you started on, if you switched levels using ‘goTo()’ it will render a different level but whatever level you started on, is the CURRENT EDITOR SELECTED LEVEL

###### all inputs in editor while typing will be accepted as valid by the engine and move objects or trigger actions in your project

R + S  opens the save panel
R + M  resets game




![Item Adjustment Window](https://github.com/WetWiredU/HomesteadEng/blob/master/wikiimg/itemadjwindow.png)

The Item Adjustment Window is, at present, the only window. This window allows you to view information about the currently targeted item and to move it in various ways.

To show this window:
1. Enter a house you own or have decorator privilege to
2. Enter editing mode on the house (F5, by default)
3. Move your cursor so the item you want to move has a halo around it
4. Press the key you bound for Homestead Engineer: Target furniture

## Menu Section
The menu allows you to select the adjustment mode with which you can manipulate the targeted object. 

Three types of adjustment are available:
* Set Location -- Directly edit the location and orientation of the object.
* Move -- Change the location of the object by a certain amount.
* Rotate -- Change the orientation of the object by a certain amount.

For each of these adjustments, up to three submodes are available:
* Absolute -- You are adjusting relative to the game world: X is West-East, Y is North-South, and Z is Down-Up
* Local -- You are adjusting relative to your own local coordinates. These could match the orientation of your house, for example
* Relative -- You are adjusting relative to the object's current location or orientation.

In addition, the menu provides two options for configuring your Local Coordinates:
* Edit origin -- Use a numeric entry mode to set the zero and rotation of your local coordinates. This is most useful for writing down a useful Local Coordinate system and restoring it later.
* Set from target -- Do not change mode, but set the local coordinates so that the currently targeted furniture is at zero, and the rotation matches that furniture. Once you get one piece of furniture perfectly aligned, you can use this command to align your coordinates to that furniture

## Adjustment Section (Mode & Coordinates)
The Mode display tells you what the Coordinates mean and what the Apply button (or Enter key) will do. See the Menu Section documentation for a summary of the Modes.  In the Set modes, the Coordinates will follow the object when it moves, until you start to change them; to discard your changes, press the Reset button. In other modes, pressing Reset will set all Coordinates to zero. You can press the Tab key to quickly switch between fields. You can press the Enter key to quickly Apply the current changes. You can press Escape to exit the edit field.

## Target Item Section
The Target Item display tells you all the relevant information about the currently targeted item
* Link -- This is a functioning item link and also serves as the item name display
* Category -- This is the main category that the game assigns this item, as seen in its tooltip and the furnishing browser
* Sub-Category -- This is the sub category that the game assigns this item, as seen in the furnishing browser
* Theme -- This is the theme or style that the game assigns this item, as seen in the Purchase tab of the furnishing browser
* Size -- This is the physical size of the object on each axis, if its rotations are all zero. It is important to note that the point from which you place the object is not directly related to its size. For some objects, that point is far outside the object!
* Origin -- This is the location of the point on the object that you grab it from, and of which you set the coordinates. Knowing this and the size can help you to center or align objects with odd origins. 
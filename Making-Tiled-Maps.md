
Executive Man lets players experience an infinite number of maps through the Tiled Map editor. To make a map here is what you need to do:

1 Download the Tiled map editor from [mapeditor.org](http://www.mapeditor.org)

2 Open Tiled, and create a new map by going File >> New

3 The New Map dialog will appear as seen below. You should keep most of the options as default, but you can change the Map Size. Executive Man uses a map height of 16, but should support nearly any width (although large maps with lots of objects can cause slow down.) You should probably try to stay under 80 tiles wide if you want your map to work on mobile devices.

4 Executive Man maps have 6 different layers inside of each map. They are as follows:
- Object Layer 1: Contains objects which are loaded by the renderer in its "initLayers" method: (platform, disappearingplatform, droppingplatform, rotatingplatform, beam, halfwaypoint, bosspoint, explosivebarrel, dialog) 
- Foreground layer displayed over the top of the map.
- Enemies layer. Enemies are initialized from this layer. Enemies are as follows (number corresponds to tile # in your tileset): 
	* 1: shieldguy 
	* 2: flood
	* 3: printer
	* 4: copter
	* 5: filing cabinet
	* 6: door
	* 7: phone
	* 8: annoyingthing
	* 9: wallgun-left
	* 10: wallgun-right
	* 11: computerguy
	* 12: sixshooter
	* 50: killcopy
	* 97: health briefcase
	* 98: extra life
	* 99: big health
	* 100: wasteman
	* 101: accountingman

- Death layer is a layer of collideable objects that kill you when you touch them. ie spikes, bottomless pits.
- Collision layer is a layer of collideable objects. ie, walls, rocks, etc.
- Background layer. Non-collideable layer used for styling background of the map.

5 Now that you have the layers created, you can create the map using the set of features provided by Tiled.

6 Next, you need to signify if your map will link to another map. You do this by editing the map properties, and adding custom properties. You need to add a "nextMapDirection" property with a value "up", "down", or "right". Which one of these you choose depends on which direction you want the next screen to be in.

7 When you are done editing your map, simply save it as a json file of the filename "something"integer.json in the leveljson/ directory. Integer corresponds to the which number the map is for that level. 1 is the first screen where the player starts, 2 is the one after that, etc. An infinite number can be stitched together in this manner. 

8 The next time the compile.sh script is run, your level's json will be converted into a normal js file in the levels/ directory. It should be of the filename "something"level.js. You'll need to add this to the compile.sh script and the testindex.html files at the very least to be able to run it.
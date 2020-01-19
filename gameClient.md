# gameClient

### this packege represents the game itself including the gui and the algorithms of the game it has the folowing classes:
* 1. Fruit/FruitInterface - represents the fruit on the map, it is posibble to eat the fruit only on the right direction, for banana from high id to low (type -1), and for apple from low id to high (type 1). every fruit has a diffrent value and sits on specifiv uniqu edge.
* 2. Robot/RobotInterface - represents the robots on the map, in manual mode you will have to move the robots to the fruits and gain score, in automatic mode you will just need to watch the robots eat the fruits by the algorithm givven to them. each robot has value (the score he gained so far) and speed, which is incresing if the robot ate enough fruits.
* 3. FruitComperator - tells which fruit has more value.
* 4. MyGameGui - the first window that apears on start up, it has the options to show instructions but the mods, and information about each level. the mods buttons are in the middle of the window and clicking on them will open a new window with the wanted mode.
* 5. MyGame
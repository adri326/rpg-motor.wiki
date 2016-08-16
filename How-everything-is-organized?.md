##The files are located in function of what they do and their use :


* the main code is located at the root directory
    * the file ```drawMap.js``` handle the canvas drawing
    * the file ```tilesReader.js``` handle the compiling and use of the tiles.json file
    * the file ```setupReader.js``` handle the loading and the parsing of the setup.json file, the completing of the load of the ```tiles.json``` (before parsing it) and the loading of the map.
    * the file ```core.js``` handle the main part of the code


* all the images are located in the ```/ressources``` folder
    * the ```/ressources``` folder is organized in themes, the only one for now is the theme basic-16
    * in a theme there are the images and the file ```tiles.json```
    * the file ```tiles.json``` contains the info about every tiles from the theme


* parties are located in the folder ```/parties/{$party}/```
    * this folder contains the ```/map folder and the file ```setup.json```
    * the folder ```/map``` contains every maps, named by their id
    * the file ```setup.json``` contains all the info about the party, like what theme to use


* the map creating and the party creating code is in the ```/create``` directory
    * the file ```core.js``` handle the main part of the code
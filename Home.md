# Neck_Veins_Web wiki

The UI parts that were not needed, were commented in the code.

## Loader.js
### Colors
This script will import an object, when a user selects the import option from the menu. If the imported object type equals .obj we change the color and add a point light to the scene. We use the "traverse" function to change the object color. More about this can be found on this [stackoverflow post](http://stackoverflow.com/questions/16491238/three-js-assign-material-color-to-object).

### Traverse
The traverse function iterates through all of the child elements of an object and returns each one of them (it gives us access to each one of them). When we find the child element we need (in our case the child elements needed are mesh and geometry), we select it and change it and than continue with or iteration.  

### Position
I found out the obj loader actually saves the data loaded to a [BufferGeometry](http://threejs.org/docs/#Reference/Core/BufferGeometry) format from [this stackoverflow answer](http://stackoverflow.com/questions/26607094/three-js-objloader-load-to-geometry-manipulate-then-save-to-buffergeometry). This format is a lot better for sending data to the GPU. The data is stored in form of attributes inside of buffers (also the reason why it's better for sending data to the GPU, and the reason why it's slightly more complicated to work with this kind of format). It's the best format for statis bojects. When we get the vertex list, we calculate their average and than move every vertex for the negative value of the average.

### Back side
Pogled sem spremenil na BackSide preprosto z dodelitvijo vrednosti THREE.BackSide spremenljivki material.side.

### Onemogoči izbiro modela
V Editor.js se nahajajo tri različne select funkcije ki sem jih zakomentiral. 

#TO-DO
* uporaba različnih senčilnikov
* možnost implementacije subdiv-a, ki je v originalni aplikacij
* možnost premikanja kamere kot v desktop appu.
* handlanje shortcuts
* gumb za reset kamere
* premik luči na lokacijo kamere 
* rotiraj model v takšen položaj kot v desktop appu
* poglej kako deluje pretvorba volumetričnih podatkov v OBJ-je.
* spremeni wiki v ingliš
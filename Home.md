# Neck_Veins_Web wiki

The UI parts that were not needed, were commented in the code.

## Loader.js
### Colors
This script will import an object, when a user selects the import option from the menu. If the imported object type equals .obj we change the color and add a point light to the scene. We use the "traverse" function to change the object color. More about this can be found on this [stackoveflow post](http://stackoverflow.com/questions/16491238/three-js-assign-material-color-to-object).

### Traverse
Traverse se dejansko sprehaja po vseh otroških elementih importiranega objekta in vsakega vrne. Ko pridemo do tistega dela ki ga potrebujemo (v našem primeru je to mesh in nato geometry) ga predelamo in gremo naprej. 

### Pozicioniranje
Iz [tega](http://stackoverflow.com/questions/26607094/three-js-objloader-load-to-geometry-manipulate-then-save-to-buffergeometry) odgovora sem izvedel, da dejansko obj loader hrani podatke v [BufferGeometry](http://threejs.org/docs/#Reference/Core/BufferGeometry), ki je veliko bolj primeren za pošiljanje podatkov v GPU. POdatke hrani v obliki atributov znotraj "bufferjev" (razlog zakaj zmanjša ceno pošiljanja podatkov v GPU).
Z BufferGeometry je zato tudi malo težje delati saj je treba pridobiti vse iz atributov. Zato je tak prikaz najbolj primeren za statične objekte, ki ne potrebujejo preveč manipulacije same geometrije.
Ko sem dobil vertexe sem izračunal njihovo povprečje in jih za negativno vrednost te točke premaknil do centra.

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
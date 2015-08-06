# Neck_Veins_Web wiki

The UI parts that were not needed, were commented in the code.

## Loader.js
### Colors
This script will import an object, when a user selects the import option from the menu. If the imported object type equals .obj we change the color and add a point light to the scene. We use the "traverse" function to change the object color. More about this can be found on this [stackoverflow post](http://stackoverflow.com/questions/16491238/three-js-assign-material-color-to-object).

### Traverse
The traverse function iterates through all of the child elements of an object and returns each one of them (it gives us access to each one of them). When we find the child element we need (in our case the child elements needed are mesh and geometry), we select it, change it and than continue with or iteration.  

### Position
I found out the obj loader actually saves the data loaded to a [BufferGeometry](http://threejs.org/docs/#Reference/Core/BufferGeometry) format from [this stackoverflow answer](http://stackoverflow.com/questions/26607094/three-js-objloader-load-to-geometry-manipulate-then-save-to-buffergeometry). This format is a lot better for sending data to the GPU. The data is stored in form of attributes inside of buffers (also the reason why it's better for sending data to the GPU, and the reason why it's slightly more complicated to work with this kind of format). It's the best format for static objects. When we get the vertex list, we calculate their average and than move every vertex for the negative value of the average.

### Back side
We change the view to BackSide simply by applying the value THREE.BackSide to the variable material.side.

### Disable selection
The Editor.js file has three different selection functions which we had to comment. 

### Light follows camera and is behind it
We set the position of the camera in the Viewport.js file in the signals.cameraChanged.add(). You can get
the camera look at vector by using [vector.applyQuaternion](http://threejs.org/docs/#Reference/Math/Vector3) and [camera.quaternion](http://threejs.org/docs/#Reference/Math/Quaternion). We subtract the cameras look at vector multiplied by a constant (in our case a 10) from the cameras current position.
We do that for x, y and z values and set them as the new position values of our scene light by using position.set().
The default position of our light found in the Loader.js file also needs a small change. We have to add a constant to the z axis to position the light behind the camera.

### Rotate around world and object axis
We use the rotateAroundWorldAxis and rotateAroundObjectAxis from [this link](http://stackoverflow.com/questions/11060734/how-to-rotate-a-3d-object-on-axis-three-js) for object rotation around object or world rotation. 

### Resetting the camera
When the user clicks the reset button we check if the sceneObject variable is set. If it's not set we notify the user that he needs to import an object. If there is an object in the scene we dispatch the editor signal cameraReset defined in Viewport.js. It's a simple function that sets the cameras position to the primary position when the editor loads, and the look at vector to the coordinates (0,0,0). We also have to set the scene light position behind the camera and the rotation to the same rotation as the camera. 

### Start rotation of model
The start rotation of the model is -132.5° on Y axis and -45° on the Z axis.

## Camera movement and rotation
For the camera movement we changed the EditorControls.js file. 
### Movement
We implemented a part of FlyControls.js found in the examples for the camera movement. First we defined the moveState, moveVector and rotationVector variables. Then we added the keydown and keyup event listeners and defined the functions for handlinng keydown and keyup events (they set the variables depending on the pressed key and call updateMovementVector and updateRotationVector functions. The updateMovementVector function calls the scope.pan function and gives it a Vector3 variable with movement directions for x, y and z coordinates.
### Rotation
The rotation is handled similar to the movement except we use the updateRotationVector function for the rotation of the camera. And use the function rotateOnAxis to set the rotation for a given axis. 

## Object rotation
We used the code from [here](https://github.com/defmech/Three.js-Object-Rotation-with-Quaternion) in combination with our own code to get the object rotation. First we define all the needed variables. Then we handle the onMouseDown event by changing the state to ROTATE and setting the start point of our mouse and our path. We get the rotation start and end point with the projectOnTrackabll function. When the mouse moves we call the handleRotation function.Here we calculate all the needed rotations and the end point of our dragging (for this frame). We have to multiply the rotation matrix of our camera (RC) with our newly calculated rotation matrix for the object (R) and the inverse rotation matrix of the camera (INVRC) So the final equation looks like this: (RC)*(R)*(INVRC). We have to do this so we rotate the object relative to the cameras view of the object. In our code we use [quaternions ](http://threejs.org/docs/#Reference/Math/Quaternion) because we don't want to encounter the gimbal lock.
> projectOnTrackball and rotateMatrix explanation needed. You can find more info on mirroring 2D mouse movement in to 3D rotation on [this link](http://www.quantimegroup.com/solutions/pages/Article/Article.html) and [this link](http://barkofthebyte.azurewebsites.net/post/2014/05/05/three-js-projecting-mouse-clicks-to-a-3d-scene-how-to-do-it-and-how-it-works)

#TO-DO
1. uporaba različnih senčilnikov
2. možnost implementacije subdiv-a, ki je v originalni aplikacij
3. handlanje shortcuts
4. loadanje mhd/raw datotek
5. premikanje/rotiranje kamere z uporabo uporabniškega vmesnika
6. prenova uporabniškega vmesnika
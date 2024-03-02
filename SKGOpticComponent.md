![image](https://github.com/SneakyKittyGameDev/SKGSFExample/assets/29245429/61dc5278-22b8-4af2-90cb-4cd592825762)
# Initalize
## Optic Mesh Name
The Optic Mesh Name is the name of the Static/Skeletal Mesh Component on your blueprint.
![image](https://github.com/SneakyKittyGameDev/SKGSFExample/assets/29245429/2ac84251-3cad-4154-a95b-f06bceda904b)
## Optic Scene Capture Component Name
The Optic Scene Capture Component Name is the name of SKGSceneCaptureComponent added to your magnified optics. This is not a mandatory field and is only used on optics that have the SKGSceneCaptureComponent on them. This is subject to modification in the future as I want to support both zooming with a scene capture as well as traditional style without.
![image](https://github.com/SneakyKittyGameDev/SKGSFExample/assets/29245429/de620fdf-4469-4926-8978-530412e96676)
## Gameplay Tags
Each component comes with the gameplay tag interface already setup in the case that you might want to utilize one of the components with GAS (Gameplay Ability System).

# Settings
## Reticle Settings
![image](https://github.com/SneakyKittyGameDev/SKGSFExample/assets/29245429/6f930e86-50b5-4bc6-a7b7-47ce86484bcd)

### Reticle Material Index
![image](https://github.com/SneakyKittyGameDev/SKGSFExample/assets/29245429/828892d6-f0cc-4623-8336-cef16c6f6256)
The Reticle Material Index is the material index that will be used for the reticle. In the examples below the Holosight has the material index of 1 while the Thermal optic has a material index of 0.

## Reticle Materials
![image](https://github.com/SneakyKittyGameDev/SKGSFExample/assets/29245429/a0d663ac-0dd6-41df-9520-6c0fc2c11540)
The Reticle Materials is an array of materials you can use to cycle between. For example if I want to be able to cycle between a red and green reticle, I would have two entries with one being red and one being green.
## Un Aimed Reticle Material - Un Aimed Capture Delay

![image](https://github.com/SneakyKittyGameDev/SKGSFExample/assets/29245429/bd6510b7-85c1-41ce-ab4c-2699af4fe123)
The Un Aimed Reticle Material and Un Aimed Capture Delay applies to magnified optics using a scene capture. When you stop aiming, it will wait the amount of time specified in the Un Aimed Capture Delay before changing the reticle material to the one specified in the Reticle Material. This is useful if you want to change it to something such as a simple glass material.

## Reticle Brightness Parameter Name - Reticle Brightness Settings - Reticle Night Vision Brightness Settings
![image](https://github.com/SneakyKittyGameDev/SKGSFExample/assets/29245429/6566adef-858e-48d2-9802-ff19e321ab1f)
The Reticle Brightness Parameter Name applies to the reticle brightness parameter in the material instance. Provided in the example project are many materials and material functions already preconfigured for you. The default parameter name "ReticleBrightness" applies to the provided material parameter names.\
The Reticle Brightness settings are different brightness levels you want the reticles to have.
The purpose of this component is to offer a simple to use flashlight and laser whether it be handheld or a firearm attachment. You do not need to setup both a flashlight and a laser, one or the other can be used such as only a flashlight or only a laser or both.
![image](https://github.com/SneakyKittyGameDev/SKGSFExample/assets/29245429/fe8dda00-0ae9-4dff-84ac-f85f1db4a96f)

# Details Panel
## Initialize
![image](https://github.com/SneakyKittyGameDev/SKGSFExample/assets/29245429/efcad58e-c201-4a4f-947e-c91114d328d3)
### Light Component Name
This is the name of the light component. In the example it is a spotlight.
![image](https://github.com/SneakyKittyGameDev/SKGSFExample/assets/29245429/835dc30d-6c4e-4258-835e-e46a12ebfac6)
### Laser Mesh Component Name
This is the name of the laser mesh to be used.
![image](https://github.com/SneakyKittyGameDev/SKGSFExample/assets/29245429/2e449ff5-d0f7-4259-92b9-c2e8b87016cc)
### Laser Dot Component Name
This is the name of the laser dot to be used.
![image](https://github.com/SneakyKittyGameDev/SKGSFExample/assets/29245429/62b9190b-fe9d-4783-b9be-7ac09b9b7fbf)
### Has Infrared Mode
If this is true, this light/laser can go in/out of infrared mode (for use with night vision).

## Settings
![image](https://github.com/SneakyKittyGameDev/SKGSFExample/assets/29245429/f0f65a03-bfd1-40c3-829d-16c7832cec11)
### Laser Settings
![image](https://github.com/SneakyKittyGameDev/SKGSFExample/assets/29245429/6255fd37-9aa0-4d8b-8d73-d68edf5da312)
#### Max Laser Distance
This is the furthest distance the laser can go. If it goes beyond this range it essentially becomes invisible.
#### Laser Scale Factor
This depends on the length of the mesh used as the laser. In the example the laser mesh is 20cm long, so a value of 20 is used for the scale factor. If it was 10cm long, a value of 10 would be used.
#### Infrared Laser Material
This section may be removed in the near future in favor of the night vision material function.
##### Laser
This is the material the laser will switch to when infrared mode is enabled.
##### Laser Dot
This is the material the laser dot will switch to when infrared mode is enabled.

### Light Settings
![image](https://github.com/SneakyKittyGameDev/SKGSFExample/assets/29245429/86099bd8-fd9e-4541-a2b5-8a26a8104621)
#### Light Strobe Interval
This is how delay between strobes when the light is set to be in strobe mode.
#### Light Intensities
This is an array of light brightness's that can be cycles through.
#### Light Intensities Infrared
This is an array of light brightness's that can be cycles through when in infrared mode.

### Light Laser Cycle Modes
If you want a tarkov like system where you have a set series of modes to cycle through rather an individual control, you would use this as you can define the modes/features for the user to cycle through.
![image](https://github.com/SneakyKittyGameDev/SKGSFExample/assets/29245429/dcf39b42-605a-4fa0-a8c9-6ba0331fb889)


# Functions

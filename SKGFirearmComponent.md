This component is exclusive to firearm usage and primarily acts as an interface between the other components. It gets paired with the SKGAttachmentManagerComponent as it binds to delegates on that component that fire off when attachments are added, removed, changed, etc and handles their setup so adding a SKGAttachmentManagerComponent in your class alongside the SKGFirearmComponent is mandatory.
![image](https://github.com/SneakyKittyGameDev/SKGSFExample/assets/29245429/62c2c352-e449-4395-8893-565df81afa84)

## Initialize:
![image](https://github.com/SneakyKittyGameDev/SKGSFExample/assets/29245429/906a7881-fb18-46ee-95d7-4800050cf442)
### Firearm Mesh Component Name:
The mesh component (static or skeletal) of your firearm.
### Attachment Manager Component Name:
The name of your attachment manager component.

## FirearmCollision:
### Use Firearm Collision:
If true, the firearm collision system will be used for this particular firearm.
### Firearm Collision Trace Diameter:
A sphere trace is used for the collision detection, this specifies how large you want the sphere to be. Default is 2cm.
### Firearm Collision Stop Aiming Distance:
If you are aiming and start to collide with a wall, this is how far the collision can be pushed back before it forces you to stop aiming.
### Firearm Collision Pose Location/Rotation:
These are the curves used for the firearm collision. The default goes into short stock and then pushes the muzzle into low port.
### Firearm Collision Pose Scale:
This controls how fast the firearm collision goes through the curves (lower = slower).
### Firearm Collision Pose Location/Rotation Interp Speed:
How fast it interpolates from the current position to the target position found in the curve.
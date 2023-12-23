# Overview
This component serves several purposes. For firearms, it allows for various offsets for third person and slight adjustments to your idle animation, aiming, movement sway, movement and rotation lag, deadzone, recoil, procedural poses, point aiming, and a few more small things. When added to attachments such as optics or lasers, it is used for aiming.

## Intended Use
You add this component to your firearm and anything you want to aim with like an optic. When added to a firearm it gives you a full suite of procedural animation features.

## How it works between firearms and attachments
Lets assume you have a Firearm and Optic with this component and the optic is on the firearm. They do not conflict with each other, however every setting except for the Aiming Settings for the optic are not used. For example, the sway, deadzone settings, rotation lag, etc are all being used by the firearm's component and not the one on the optic, but the Aiming Settings are being used by the optic.

## Configuring
## Initialize:
### Procedural Mesh Name:
This is the name of the mesh that the component finds and stores for use in calculating information such as the aiming. This would be the static or skeletal mesh component of your firearm, optic, laser, etc.
### Procedural Aim Socket Names:
These are the sockets to be used for aiming. For an optic where you want a single aim point, you would create a socket with the name X and position it in the center of the glass. Make sure the socket name matches that in the Procedural Aim Socket Names array. You can have as many of these as you wish.
### Right Hand Dominate Point Aim Aim Socket Index:
This is the socket to be used for point aiming with firearms. This is useful for the component on a firearm. To use this, make a socket on the firearm mesh and name it X, offset this and rotate it around (such as canting it by 45 degrees) and put that socket name X in the Procedural Anim Socket Names array. Set the index to match whichever index that socket name X is in the array.
### Left Hand Dominate Point Aim Aim Socket Index:
Same as the above, used when you switch hands (going right to left handed).
### Procedural Anim Gameplay Tag:
This is used with my system in the anim graph, but it is optional. This is used as an identifier of "what am I holding" in the anim graph in the Blend Poses by Gameplay Tag node at the start. You do not need to use this if you have your own system in place.
### Gameplay Tags
Every component has this interface implemented, but it is not used anywhere, only exists if you want to use it.

## Procedural:
### Aiming Settings:
#### Aiming Distance:
This is how close/far you want to be from the aiming point (such as being closer or further from the optic when you aim).
#### Use Fixed Aiming Distance:
If this is true, when you aim your camera will be a specific distance (defined in Aiming Distance) from the optic. For example, lets say you have an optic at the rear of the firearm and your Aiming Distance is set to 10. Your camera will be 10cm away from the aiming point of the optic. Now lets say you move the optic to the front of the firearm, such as at the end of the handguard. Your camera will still be 10cm away from the aiming point of the optic. If this was false, you can move your firearm up/down the rail however much you want and your position wont change.
### Base Pose offset:
This is used to modify your idle pose. If you do not have the ability to adjust your idle animation, you can use this option to alter it a bit. There are first and third person settings. For First Person Offset, it will apply to the local client if you are not using third person mode. For Third Person Offset it will only be applied to remote clients, or a local client using third person mode.
#### Third Person Right Handed Aiming Offset:
This works very much like the Base Pose Offset for the Third Person Offset. For remote clients or a local client using third person mode, it will adjust the position of the firearm when you aim so you can get it to line up how you want for third person view.
#### Third Person Left Handed Aiming Offset:
Same as the above but for when you change to left handed mode.
### Movement Sway Settings:
#### Use Movement Sway:
If true, the system will apply/handle movement sway
#### Movement Location Settings:
##### Movement Sway Multiplier:
How much to amplify the sway
##### Movement Sway Multiplier Interpolation Rate:
How fast to interpolate between different Movement Sway Multipliers.
##### Movement Sway Curve:
The curve used to define the sway itself.
##### Movement Sway Interp Speed:
Interpolate speed in which it interpolates from its current position in the curve to the target (next) position in the curve.
#### Movement Rotation Settings:
Same as the above, just for rotation instead of location.
### Movement Lag Settings:
#### Use Movement lag:
If true, the system will apply/handle movement lag.
#### Movement Lag Left Right Max:
The max the procedurals will move left/right.
#### Movement Lag Up Down Max:
The max the procedurals will move up/down.
#### Movement Lag Multiplier:
How much additionally to add to the movement lag calculation (higher values = more movement).
#### Movement Lag Interp Speed:
How fast to interpolate to the target movement lag position (more = faster).
### Rotation Settings - Pending rename to Rotation Lag Settings:
The same as the above but for rotation.
### Deadzone Settings:
#### Use Deadzone:
If true, the system will apply/handle deadzone.
#### Pitch Rate:
The speed at which the pitch (up/down) will be added to the deadzone.
#### Yaw Rate:
The speed at which the yaw (left/right) will be added to the deadzone.
#### Pitch Limit:
The limit of pitch (up/down) the deadzone maxes out at.
#### Yaw Limit:
The limit of yaw (left/right) the deadzone maxes out at.
#### Interpolation Speed:
Speed at which we interpolate from the current deadzone position to the next (smaller = slower which can make it lag behind your mouse a bit if you wish for that effect).
### Recoil Settings:
#### FOR ALL Recoil Pitch/Yaw/Roll/X/Y/Z Random:
These are values to randomize the recoil from a min/max (-5 and 5 on the yaw will mean -5 left and 5 right, somewhere in-between will be selected).
#### Recoil Control Rotation Curve:
This curve is applied to your controllers rotation which will affect your camera (think simulating moving your mouse).
#### Recoil Location Curve:
This curve is applied to the firearm and only affects the location.
#### Recoil Location Interp To None Speed:
The speed at which the location recoil is interpolated back to 0.
#### Recoil Rotation Curve:
This curve is applied to the firearm and only affects the rotation.
#### Recoil Rotation Interp To None Speed:
The speed at which the rotation recoil is interpolated back to 0.
### Pose Settings:
This is an array of custom poses. More can be read about them on another page of the wiki, hopefully I remember to edit this to provide a link to it, if I forgot let me know, or look to the right to find the page on poses.
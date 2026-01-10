This component serves several purposes. For firearms, it allows for various offsets for third person and slight adjustments to your idle animation, aiming, movement sway, movement and rotation lag, deadzone, recoil, procedural poses, point aiming, and a few more small things. When added to attachments such as optics or lasers, it is used for aiming. The settings have many settings for Spring Interpolation for Stiffness, Critical Dampening Factor, Mass, and Target Velocity Amount. If you are unsure what these are for, google them as the settings are exposed for all spring interpolation procedurals.


### SKGPDAProceduralAnimInitialize
<img width="581" height="407" alt="image" src="https://github.com/user-attachments/assets/70546c67-93cc-44e6-9a52-9b1b66338f58" /><br>
<img width="796" height="707" alt="image" src="https://github.com/user-attachments/assets/411f7d14-8f9d-40f9-82b1-263caee1768e" /><br>
- ProceduralMeshName: This is the name of the mesh component that will contain the ProceduralAimSocketNames such as a Firearm mesh or Optic mesh.
- ProceduralAimSocketNames: These are the aim sockets. For most games, a single aim socket is sufficient, but you can have several. For example, the Elcan optic has built in iron sights on the top of the housing, so it can have 2. Look at the reference to the above image, that optic has 3 so I added 3 aim sockets that the player can cycle between while playing.
- RightHandDominatePointAimAimSocketIndex: This is typically only going to be on firearms. If you want to point aim (typically represented in games by rolling the firearm and not aiming with the sights) while in right handed mode, this is the socket that gets used.
- LeftHandDominatePointAimAimSocketIndex: Same as the above but for left handed mode.
- CanUseLeftHandDominate: Whether or not you can use left handed mode (again this is intended to be used solely on whatever actor your holding) when trying to switch.
- ProceduralAnimGameplayTag: This is useful if you are trying to setup your anim graph to blend by gameplay tag for an idle animation. For example, if you had an M4 and a SKS, the M4's SKGDAProceduralAnimInitializeSettings will have the M4 tag here, the SKS would have the SKS tag. Then in your anim graph, you can simply fetch the tag from the procedural anim component of whatever your holding and blend with it. This is optional.
- GameplayTags: Tags you want this data asset to have. No use by default.

## Settings
### SKGPDAAimingSettings
<img width="384" height="336" alt="image" src="https://github.com/user-attachments/assets/b659e9d0-b80f-462c-94b7-d712ba735842" /><br>
- ForwardAxis: This is the forward axis of the mesh you are using. Epic states that X is forward in the engine, but they produce content in their examples with Y forward meshes. The meshes provided in this example project are Y forward, so the Forward Axis is set to Y.
- AimingDistance: This is the default aiming distance you want to use. For example, if this is on a firearm with a value of 8, the aim point will be 8 units in front of the root of the firearm (in the example m4, the root is at the pistol grip, so 8 units in front of that is how far away the firearm will be. This is hard to describe so I recommend playing around with it). If you add an optic with an AimingDistance of 5, this will be added to 13 units in front of the root.
- bUseFixedAimingDistance: Following the above scenario, if you enabled this on your optic, then regardless of where the optic is on your firearm and whatever AimingDistance settings were set on the firearm, your optics aim socket will be 5 units in front of your camera (assuming AimingDistance is set to 5).
- DefaultAimingSpeed: This is read from the SKGProceduralAnimComponent on whatever you are holding, such as a firearm. It does not get overridden by any attachments on the firearm by default. To have attachments affect your aiming speed, you will want to incorporate the provided stats system.
- bAllowCameraZoom: If this is true, when you aim your camera will zoom in by CameraZoomPercentage percent at the CameraZoomInterpSpeed.
- CameraZoomPercentage: How much the camera should zoom in while aiming.
- CameraZoomInterpSpeed: How fast the camera should zoom in/out when aiming.
- bCanAim: Whether or not this procedural anim component can be used to aim.

### SKGPDACycleAimingPointSettings
<img width="450" height="400" alt="image" src="https://github.com/user-attachments/assets/c9799145-d104-4424-8f2c-dc1d1a41d520" /><br>
These are the settings that apply when you cycle between aiming points. This can be going to/from point aiming, to/from different optics, or to/from different aiming sockets on the same optic.

### SKGPDADeadzoneSettings
<img width="443" height="325" alt="image" src="https://github.com/user-attachments/assets/ab4ee21a-d904-4e4b-97fa-a4e032f16cce" /><br>
- bUseDeadzone: Whether or not to use deadzone. You can also not add this data asset and achieve the same effect.
- PitchRate: This is the rate at which the deadzone pitch (up/down) will move in relation to your camera. Higher = faster.
- YawRate: Same as the above but left/right.
- PitchLimit: This is the limit of how high/low what your holding can move in relation to your camera. Higher = more.
- YawLimit: Same as the above but left/right.
- InterpolationSpeed: This is how fast what your holding will move to the new point. Higher = faster, lower = more smoothed out and slower.
- bDisableDeadzoneWhileAiming: If true, deadzone will be disabled when aiming.
- bAlwaysInterpolateBackToCenter: If true, deadzone will interpolate itself back to center when you are not moving your mouse.
- InterpolateBackToCenterSpeed: This is the speed at which deadzone will be interpolating back to center. Higher = move to center faster.
- DeadzoneAimingDisableInterpolationSpeed: This is the same as the above, but only applies when bDisableDeadzoneWhenAiming is true. When you aim, this is the speed at which the aim point interpolates back to the center of the screen.

### SKGPDAMovementLagSettings
<img width="708" height="500" alt="image" src="https://github.com/user-attachments/assets/244cec9d-e446-4b6b-ac15-cbf34bd46e99" /><br>
- bUseMovementLag: Whether or not we want to use movement lag. Can get the same effect by not setting this data asset.
- bDisableForwardMovementLagWhenAiming: If true, the pitch of the firearm (up/down) will not happen when moving forward/backward when aiming.
- bUseSpringInterpolation: If true, the movement lag will use spring interpolation, if false it will use normal interpolation (InterpSpeed).
- ForwardBackwardNormalizedMax: The smaller the value, the more the pitch of the firearm will change as you move forward/backward.
- LeftRightNormalizedMax: Same as the above but with left/right movement and it affects the roll of the firearm.
- UpDownNormalizedMax: Same as the above but with up/down movement such as crouching or jumping.
- ForwardBackwardMultiplier: This is the multiplier for forward/backward movement. Setting it to a negative inverts the direction.
- Multiplier: Same as the above for for the Pitch/Yaw/Roll.
- InterpSpeed: This is the interpolation speed for when bUseSpringInterpolation is set to false.

### SKGPDAMovementSwaySettings
<img width="520" height="462" alt="image" src="https://github.com/user-attachments/assets/fbca8093-3171-494e-b383-567af54df60f" /><br>
Location and Rotation settings are the same, one is for held actor location movement, one is for held actor rotation.
- bUseMovementSway: Whether or not we want to use movement sway. Can get the same effect by not setting this data asset.
- Multiplier: This is how much to multiply the Curve's values by so you can get different amounts of movement from the same curves.
- MultiplierInterpolationRate: You can control the multplier at runtime by calling SetMovementSwayMultiplier on the SKGShooterPawnComponent that your pawn has, likewise this can be reset to the default by calling ResetMovementSwayMultiplier. The MultiplierInterpolationRate is what lets the change in this multiplier be smooth.
- Curve: This is the curve used for the XYZ.
- InterpSpeed: This is for interpolating through the curve. Useful if you wish to switch curves at runtime to help blend it out.

### SKGPDAProceduralOffsets
<img width="687" height="550" alt="image" src="https://github.com/user-attachments/assets/6068277f-18f0-48c5-894b-143f079a8dd5" /><br>
- First/ThirdPersonBasePoseOffset: This affects the base pose so you can modify your idle position and everything without needing to adjust your animations. I do recommend not doing this and instead doing it by correcting your animations.
- ThirdPersonRightHandedAimingOffset: This offset is for when you are aiming. If you are watching someone else aim with no offset, the optic will align directly in front of the camera which is likely in the center of your characters head. This lets you see the person aiming with an offset instead so you can bring the firearm over to the shoulder.
- ThirdPersonLeftHandedAimingOffset: Same as the above but used when you are in left hand dominant mode.

### SKGPDAProceduralPoseSettings
<img width="621" height="1151" alt="image" src="https://github.com/user-attachments/assets/85461046-fd5d-4781-a3d0-e4fbd336b85c" /><br>
- See the [Creating a custom pose page](Creating-a-custom-pose).
- LocationCurve: This is the curve that manipulates the location of the held actor.
- RotationCurve: This is the curve that manipulates the rotation of the held actor.
- PlayRate: This is how fast it will move through the curve. Higher = faster.
- CurveEndTime: This is the last frame that contains a key in either the location or rotation. If the location ends at frame 6, but rotation ends at frame 10, set this to 10.
- CurveTag: This is the identifier for the pose. The above screenshot uses Poses.HighPort, so if you want to enter the HighPort pose, you pass in the tag Poses.HighPort to the PerformProceduralPose function off the SKGShooterPawnComponent.
- Interpolate: This is whether or not you want to interpolate throughout the pose. This is useful for switching between poses partway between or starting and canceling a pose so it blends out.
- InterpolateConstant: This just changes the interpolation type to a constant interp.
- InterpolationTime: This is how many frames it will interpolate through before it stops (in the screenshot it's set to 5, meaning it will only interpolate for the first 5 frames).
- InterpolationSpeed: This is how fast the interpolation rate is.
- InterpolationSpeedMultiplier: TODO

### SKGPDARecoilSettings
<img width="533" height="1099" alt="image" src="https://github.com/user-attachments/assets/0143a273-8ea5-49e5-a708-ef732d9bfcbe" /><br>
- Recoil is driven by a curve, so control rotation will have a curve, location and rotation of the held actor will also have one. The Random variables are to add variation. For example with the RecoilRotation PitchRandom, it is between 2 and 5. This means each time you shoot, the muzzle will flip up a different amount.

### SKGPDARotationLagSettings
<img width="677" height="602" alt="image" src="https://github.com/user-attachments/assets/07ff7b28-861d-4999-afcc-666d6e82ed8d" /><br>
- These settings are performed via your rotation IE your mouse movement as you turn left/right/up/down.
- bUseRotationLag: If false, rotation lag will not be used. Not setting the data asset also gives the same effect.
- bUseSpringInterpolation: Whether or not to use spring interpolation.
- MaxRotation: What is the max rotation in the Pitch/Yaw/Roll that the rotation lag can rotate to.
- MaxLocation: Same as the above but for location.
- RotationMultiplier: How much to increase the rotation amount by. Higher = more influence from your rotation.
- LocationMultiplier: Same as the above but for location.

### Procedural Aim Socket Names
These are the sockets to be used for aiming. For an optic where you want a single aim point, you would create a socket with the name X and position it in the center of the glass. Make sure the socket name matches that in the Procedural Aim Socket Names array. You can have as many of these as you wish. In the example below with this Elcan, you would have two, one for the glass and one for the iron sights on top of the body.
![image](https://github.com/SneakyKittyGameDev/SKGSFExample/assets/29245429/bd3dbcb5-34ec-4cc6-b870-30bcc14dacc1)
### Right Hand Dominate Point Aim Aim Socket Index
This is the socket to be used for point aiming with firearms. This is useful for the component on a firearm. To use this, make a socket on the firearm mesh and name it X, offset this and rotate it around (such as canting it by 45 degrees) and put that socket name X in the Procedural Anim Socket Names array. Set the index to match whichever index that socket name X is in the array.
### Left Hand Dominate Point Aim Aim Socket Index
Same as the above, used when you switch hands (going right to left handed).
### Procedural Anim Gameplay Tag
This is used with my system in the anim graph, but it is optional. This is used as an identifier of "what am I holding" in the anim graph in the Blend Poses by Gameplay Tag node at the start. You do not need to use this if you have your own system in place.
### Gameplay Tags
Each component comes with the gameplay tag interface already setup in the case that you might want to utilize one of the components with GAS (Gameplay Ability System).

## Procedural
![image](https://github.com/SneakyKittyGameDev/SKGSFExample/assets/29245429/c53ebfd4-d5d9-467a-b4c4-fe97a9ca3fda)
### Aiming Settings
![image](https://github.com/SneakyKittyGameDev/SKGSFExample/assets/29245429/45030324-737a-4527-b6f2-375d9d0f3a9e)
#### Forward Axis
This is the axis your firearm/optic/etc is. The provided example firearms are Y forward similar to Lyra so Y is default, if your firearm is X forward then you would change this to X.
#### Aiming Distance
This is how close/far you want to be from the aiming point (such as being closer or further from the optic when you aim).
#### Use Fixed Aiming Distance
If this is true, when you aim your camera will be a specific distance (defined in Aiming Distance) from the actor. For example, lets say you have an optic at the rear of the firearm and your Aiming Distance is set to 10. Your camera will be 10cm away from the aiming point of the optic. Now lets say you move the optic to the front of the firearm, such as at the end of the handguard. Your camera will still be 10cm away from the aiming point of the optic. If this was false, you can move your firearm up/down the rail however much you want and your position wont change.
#### Can Aim
If true, you can aim with the actor, if false you cannot. This is toggleable

### Base Pose offset
![image](https://github.com/SneakyKittyGameDev/SKGSFExample/assets/29245429/abd1eb6f-c024-4731-ad88-e8964842fa6a)
This is used to modify your idle pose. If you do not have the ability to adjust your idle animation, you can use this option to alter it a bit
#### First Person offset
This is the offset that will only be applied to the local client.
#### Third Person Offset
This is the offset that will only be applied to remote clients or the local client if the UseThirdPerson is set in the SKGShooterPawnComponent.

#### Third Person Right Handed Aiming Offset
![image](https://github.com/SneakyKittyGameDev/SKGSFExample/assets/29245429/35bec8b5-fb78-4bad-889e-2fe412bc2169)
This works very much like the Base Pose Offset for the Third Person Offset. For remote clients or a local client using third person mode, it will adjust the position of the firearm when you aim so you can get it to line up how you want for third person view.
#### Third Person Left Handed Aiming Offset
Same as the above but for when you change to left handed mode.

### Cycle Aiming Point Settings
![image](https://github.com/SneakyKittyGameDev/SKGSFExample/assets/29245429/0c7ad4e8-5b80-4d4c-af6d-bdd3185643b7)
#### Use Spring Interp For Cycling Aiming Point
If true, it will use spring interpolation for cycling the aiming point. By cycling aiming points I mean your aim changing between different actors (such as optics) or aiming points on the same actor. If false it will use standard linear interpolation similar to that found in games like Tarkov.
#### Spring Interp Settings
Google these as they are standard for all spring interpolation.

### Movement Sway Settings
![image](https://github.com/SneakyKittyGameDev/SKGSFExample/assets/29245429/c6696f27-d3fa-4eb7-ae18-ef78f6e7a803)
#### Use Movement Sway
If true, the system will apply/handle movement sway. If false it will be bypassed.
#### Movement Location/Rotation Settings
##### Multiplier
This is how much the curve is scaled. Higher = more sway.
##### Multiplier Interpolation Rate
How fast to interpolate between different Movement Sway Multipliers.
##### Curve
The curve used to define the sway itself.
##### Interp Speed
Interpolate speed in which it interpolates from its current position in the curve to the target (next) position in the curve.
#### Movement Rotation Settings
Same as the above, just for rotation instead of location.

### Movement Lag Settings
![image](https://github.com/SneakyKittyGameDev/SKGSFExample/assets/29245429/aef1274a-3978-4c16-b613-f9897aed65a3)
#### Use Movement lag
If true, the system will apply/handle movement lag.
#### Use Spring Interpolation
If true, it will use spring interpolation rather than linear interpolation.
#### Spring Interp Settings
Google these as they are standard for all spring interpolation.
#### Left Right Max
The max the procedurals will move left/right.
#### Up Down Max
The max the procedurals will move up/down.
#### Multiplier
How much additionally to add to the movement lag calculation (higher values = more movement).
#### Interp Speed
How fast to interpolate to the target movement lag position (more = faster), not for Spring Interpolation.
### Rotation Lag Settings
The same as the above but for rotation.

### Deadzone Settings
![image](https://github.com/SneakyKittyGameDev/SKGSFExample/assets/29245429/b5447843-16de-45f4-8cf5-260d00691a94)
#### Use Deadzone
If true, the system will apply/handle deadzone.
#### Pitch Rate
The speed at which the pitch (up/down) will be added to the deadzone.
#### Yaw Rate
The speed at which the yaw (left/right) will be added to the deadzone.
#### Pitch Limit
The limit of pitch (up/down) the deadzone maxes out at.
#### Yaw Limit
The limit of yaw (left/right) the deadzone maxes out at.
#### Interpolation Speed
Speed at which we interpolate from the current deadzone position to the next (smaller = slower which can make it lag behind your mouse a bit if you wish for that effect).
#### Disable Deadzone When Aiming
If true, deadzone will be disable when you aim, and active when you are not aiming.
#### Deadzone Aiming Disable Interpolation
This is used in conjunction with Disable Deadzone When Aiming. This is the interpolation rate for going from not aiming from the hip with deadzone to aiming to the center without deadzone.

### Recoil Settings
![image](https://github.com/SneakyKittyGameDev/SKGSFExample/assets/29245429/b3afcea0-54a2-483b-8d2c-0e7e8a827e82)
#### Control/Location/Rotation Curve:
These are the curves used to drive the recoil as recoil will follow them. Control is for your controllers rotation, Location and Rotation are for the firearm.
#### Control/Location/Rotation Random:
These are values to randomize the recoil from a min/max (-5 and 5 on the yaw will mean -5 left and 5 right, somewhere in-between will be selected).
#### Location Interp To None Speed
The speed at which the location recoil is interpolated back to 0.
#### Rotation Interp To None Speed
Same as the above but for rotation.

### Pose Settings
![image](https://github.com/SneakyKittyGameDev/SKGSFExample/assets/29245429/1364b2be-d46d-46b5-99dd-809efe5a0e98) \
This is an array of custom poses. More can be read about them on [this page](Creating-a-custom-pose) of the wiki.


# Functions
## Aim Category
### GetProceduralAimingSettings
This function returns the current aiming settings used for this component.
### CanAim
This function returns true based on whether or not the component [can aim](#can-aim), false if not aimable.
### SetCanAim
This function sets whether or not this procedural anim component is aimable.
### GetAimWorldTransform
This function returns the aim socket transform in world space.
### CycleAimSocket
This function will cycle which aim socket is used on the optic. For example, an Elcan would have two aim points, one through the optic and one ontop of the housing (the build in iron sights) so you would utilize the [Procedural Aim Socket Names](#procedural-aim-socket-names) and this function allows you to cycle between them.
![image](https://github.com/SneakyKittyGameDev/SKGSFExample/assets/29245429/e352587c-40e4-4d7e-ae34-820ba919e09e)
### StartPointAiming
This function will start using the point aiming socket on the component.
### StopPointAiming
This function will stop using the point aiming socket on the component and switch back to the normal aim sockets.
### UpdateAimOffset
This function is called automatically by the [SKGShooterPawnComponent](SKGShooterPawnComponent) and [SKGFirearmComponent](SKGFirearmComponent) to set and update the aim socket for use with the procedurals.

## Pose Category
### GetPose
This function returns true if the pose is found and output the found pose based on the given tag.

## Getters
### GetAimOffset
This function returns the aim offset.
### GetProceduralAnimMesh
This function returns the mesh used with the system.
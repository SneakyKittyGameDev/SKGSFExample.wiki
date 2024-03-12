# Overview
This component is what gets added to your pawn and allows you to easily interface with the rest of the system. It is where you Set and Get the held actor that is to be used with the rest of the system and has helper functions to get access to the current held actor's SKGFirearmComponent, SKGProceduralAnimComponent, SKGOpticComponent, etc.
![image](https://github.com/SneakyKittyGameDev/SKGSFExample/assets/29245429/190b3cc7-3f61-4499-b577-571f487bfae0)

# Details
## Initialize:
### Linked Anim Layer Class
This is the class to use for the procedurals that inherits from my anim instance. This is useful if you want to utilize the linked anim layer setup for a cleaner anim graph.
### Auto Setup Linked Anim Layer
If true, the [Linked Anim Layer Class](#linked-anim-layer-class) will be automatically setup.
### Use Single Mesh:
If true, Third Person Mesh Component Name or First Person Mesh Component Name will be used (whichever one it finds) rather than both and treats them as the same.
### Third Person Mesh Component Name:
This is the name of your third person mesh on your pawn. In the ACharacter class this defaults to CharacterMesh0.
### First Person Mesh Component Name:
This is the name of your first person mesh on your pawn. You do not need a first person mesh if you are doing true first person.
### Camera Component Name:
The name of your camera component on the pawn.
### Camera Attached Socket:
The name of the socket that your camera gets attached to.
### Replicate Remote Yaw:
Since unreal by default does not replicate your yaw, I have provided a system that lets you get a replicated control rotation (pitch and yaw are compressed into a Byte and uncompressed when received).
### Remote Yaw Replication Rate:
The rate at which the Yaw will be replicated. It only gets replicated when the mouse moves via the SetMouseInput function (also used for deadzone).
### Night Vision Material Parameter Collection:
Usage covered in the Night Vision section of the Wiki.

## Free Look:
### Auto Set Use Controller Rotation Yaw:
If true, this will auto set whether or not your pawn has bUseControllerRotationYaw enabled.
### Max Pitch UP/Down/Left/Right:
How much you can rotate in the corresponding directions from center when free looking.
## Leaning - In progress:
### Max Lean Left/Right Angle:
How much you can lean to the corresponding angle.

## Leaning
### Use Spring Interp
If true, it will utilize spring interpolation for the to/from when leaning/unleaning.
### Spring Interp Settings
Google these as they are standard for all spring interpolation.
### Max Lean Left/Right Angle
This is the max angle you can lean left/right. The max is 45 due to compression, however you can stack this with more than 1 lean node in the anim graph to lean as far as you want.

## Debug
### Print Hit
This is specific to firearm collision, but it will print out the hit actor to the screen from the firearm collision trace.
### Draw Debug Trace
This is specific to firearm collision, but it will draw the debug trace of the firearm collision trace.
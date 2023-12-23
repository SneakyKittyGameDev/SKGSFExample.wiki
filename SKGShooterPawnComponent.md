# Overview
This component is what gets added to your pawn and allows you to easily interface with the rest of the system. It is where you Set and Get the held actor that is to be used with the rest of the system and has helper functions to get access to the current held actor's SKGFirearmComponent, SKGProceduralAnimComponent, SKGOpticComponent, etc.

## Initialize:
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
## Firearm Collision:
### Firearm Collision Channel:
The collision/trace channel to be used for firearm collision detection. I always recommend making a dedicated channel just for this purpose.
## Leaning - In progress:
### Max Lean Left/Right Angle:
How much you can lean to the corresponding angle.
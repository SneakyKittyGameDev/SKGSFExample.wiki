The purpose of the implementation of data assets is to make adjustments easier, allow for more reusability, and reduce the need for blueprint objects. For example, lets say we had a firearm (M4) class that a designer wanted to tweak the aiming settings on so when you ADS, the firearm is moved closer. Instead of having to check out/modify the actual M4 firearm bp class, the designer can simply open the data asset for the aiming settings used on the M4, make the adjustment, and save. Likewise when constructing actors from data (not using blueprint classes for everything), it is much easier to set a data asset on a component such as the SKGProceduralAnimComponent as you can just give it the SKGPDAAimingSettings instead of going through each property and manually setting it one by one.

# SKGProceduralAnimComponent / SKGOffhandIKComponent
## Initialize Data Assets
### SKGPDAOffhandIKInitialize
<img width="347" height="182" alt="image" src="https://github.com/user-attachments/assets/77a490ec-f3a2-4fcd-9a47-5af96694c85f" /><br>
- OffhandIKMeshName: This is the name of the mesh component that will contain the Left and Right HandIKSocketName, such as a firearm, handguard, forward grip, etc.
- LeftHandIKSocketName: This is the name of the left hand ik socket on the mesh defined in OffhandIKMeshName. If you are in the typical right hand dominate (right handed) this is the socket that will be used. If you call SetOffhandIKToLeftHand (this is the default) it will use the this socket.
- RightHandIKSocketName: This is the name of the right hand ik socket on the mesh defined in OffhandIKMeshName. If you are in the left hand dominate (left handed) mode then this is the socket that will be used. If you call SetOffhandIKToRightHand it will use this socket.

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

### SKGPDACycleAimingPointSettings

### SKGPDADeadzoneSettings

### SKGPDAMovementLagSettings

### SKGPDAMovementSwaySettings

### SKGPDAOffhandIKSettings

### SKGPDAProceduralOffsets

### SKGPDAProceduralPoseSettings

### SKGPDARecoilSettings

### SKGPDARotationLagSettings

The purpose of the implementation of data assets is to make adjustments easier, allow for more reusability, and reduce the need for blueprint objects. For example, lets say we had a firearm (M4) class that a designer wanted to tweak the aiming settings on so when you ADS, the firearm is moved closer. Instead of having to check out/modify the actual M4 firearm bp class, the designer can simply open the data asset for the aiming settings used on the M4, make the adjustment, and save. Likewise when constructing actors from data (not using blueprint classes for everything), it is much easier to set a data asset on a component such as the SKGProceduralAnimComponent as you can just give it the SKGPDAAimingSettings instead of going through each property and manually setting it one by one.

# Procedurals
## Initialize Data Assets
### SKGPDAOffhandIKInitialize
<img width="347" height="182" alt="image" src="https://github.com/user-attachments/assets/77a490ec-f3a2-4fcd-9a47-5af96694c85f" /><br>
- OffhandIKMeshName: This is the name of the mesh component that will contain the Left and Right HandIKSocketName, such as a firearm, handguard, forward grip, etc.
- LeftHandIKSocketName: This is the name of the left hand ik socket on the mesh defined in OffhandIKMeshName. If you are in the typical right hand dominate (right handed) this is the socket that will be used. If you call SetOffhandIKToLeftHand (this is the default) it will use the this socket.
- RightHandIKSocketName: This is the name of the right hand ik socket on the mesh defined in OffhandIKMeshName. If you are in the left hand dominate (left handed) mode then this is the socket that will be used. If you call SetOffhandIKToRightHand it will use this socket.

### SKGPDAProceduralAnimInitialize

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

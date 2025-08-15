The purpose of the implementation of data assets is to make adjustments easier, allow for more reusability, and reduce the need for blueprint objects. For example, lets say we had a firearm (M4) class that a designer wanted to tweak the aiming settings on so when you ADS, the firearm is moved closer. Instead of having to check out/modify the actual M4 firearm bp class, the designer can simply open the data asset for the aiming settings used on the M4, make the adjustment, and save. Likewise when constructing actors from data (not using blueprint classes for everything), it is much easier to set a data asset on a component such as the SKGProceduralAnimComponent as you can just give it the SKGPDAAimingSettings instead of going through each property and manually setting it one by one.

# Procedurals
## Initialize Data Assets
### SKGPDAOffhandIKInitialize
<img width="347" height="182" alt="image" src="https://github.com/user-attachments/assets/77a490ec-f3a2-4fcd-9a47-5af96694c85f" /><br>
- OffhandIKMeshName:
- LeftHandIKSocketName: 
- RightHandIKSocketName: 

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

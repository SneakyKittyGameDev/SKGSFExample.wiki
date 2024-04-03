Both the Pawn and Character class are supported so you can utilize this plugin with the General Movement Component. For this writing I will refer to characters/pawns as just pawn. When I say pawn I'm referring to both.

# Components
To begin, you will want to add a [SKGShooterPawnComponent](SKGShooterPawnComponent) to your pawn. This component acts as the main interaction point between you and the rest of the systems. Follow the setup on the [SKGShooterPawnComponent](SKGShooterPawnComponent) page to configure it with your pawn.

# Skeleton Setup
The procedurals rely on a few virtual bones. For firearm collision there is a VB FirearmCollision bone, and for the rest there are the VB ik_hand_gun_parent, VB ik_hand_gun_ads, and VB ik_hand_gun. VB ik_hand_gun_ads and VB ik_hand_gun are children of VB ik_hand_gun_parent. Lastly there is a camera socket that goes on the head.

### VB ik_hand_gun_parent
Right click on the head bone and select Add Virtual Bone. For the Target Bone, select head. Name it VB ik_hand_gun_parent.
### VB ik_hand_gun_ads
Right click on the VB ik_hand_gun_parent bone and select Add Virtual Bone. For the Target Bone, select head. Name it VB ik_hand_gun_ads.
### VB ik_hand_gun
Right click on the VB ik_hand_gun_parent bone and select Add Virtual Bone. For the Target Bone, select ik_hand_gun. Name it VB ik_hand_gun.
![image](https://github.com/SneakyKittyGameDev/SKGSFExample/assets/29245429/25a93681-dd2e-4cb6-a213-7542e925e132)

### VB FirearmCollision
This virtual bone can go anywhere on the upper body (spine_01 and down) and it will function the same. In the example I put it on spine_01. Right click on the spine_01 bone and select Add Virtual Bone. For the Target Bone, select spine_01. Name it VB FirearmCollision.
![image](https://github.com/SneakyKittyGameDev/SKGSFExample/assets/29245429/6cb16cd8-c181-4bbe-a06d-5083a85a0a64)

### Camera Socket
Right click on the head bone and select Add Socket. Name this socket anything you want as it can be set in the [SKGShooterPawnComponent Camera Attached Socket name](SKGShooterPawnComponent#camera-attached-socket)
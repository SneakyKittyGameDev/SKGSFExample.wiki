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
Right click on the VB ik_hand_gun_parent bone and select Add Virtual Bone. For the Target Bone, select ik_hand_gun. Name it VB ik_hand_gun.\
![image](https://github.com/SneakyKittyGameDev/SKGSFExample/assets/29245429/25a93681-dd2e-4cb6-a213-7542e925e132)

### VB FirearmCollision
This virtual bone can go anywhere on the upper body (spine_01 and down) and it will function the same. In the example I put it on spine_01. Right click on the spine_01 bone and select Add Virtual Bone. For the Target Bone, select spine_01. Name it VB FirearmCollision.\
![image](https://github.com/SneakyKittyGameDev/SKGSFExample/assets/29245429/6cb16cd8-c181-4bbe-a06d-5083a85a0a64)

### Camera Socket
Right click on the head bone and select Add Socket. Name this socket anything you want as it can be set in the [SKGShooterPawnComponent Camera Attached Socket name](SKGShooterPawnComponent#camera-attached-socket). By default is it S_Camera.\
![image](https://github.com/SneakyKittyGameDev/SKGSFExample/assets/29245429/57caa19c-4c41-49a2-9d4a-b3819623ed2b)\
You will want to position this socket where you want. Some people want it in the middle of the eyes, some might want to favor the right eye. In the example I positioned it just in front of the right eye. Once positioned, this socket will need to be rotated. Go back to your pawn and attach the Camera Component to the Camera socket and you will see it it rotated incorrectly.\
![image](https://github.com/SneakyKittyGameDev/SKGSFExample/assets/29245429/76903e78-19f8-4c87-a98a-535dd70bbb7c)
Rotate the socket around until the camera is facing forwards and upright. If you are using the Unreal Engine mannequin or similar, you can just use these values for the sockets rotation: (Pitch=-0.000000,Yaw=89.999420,Roll=-90.000000) and the camera will be facing correctly.\
![image](https://github.com/SneakyKittyGameDev/SKGSFExample/assets/29245429/568af692-5705-4d61-9eb2-1dbbf0c480e2)

### Blend Mask
By default the example uses a blend mask to use with layered blend per bone rather than using the filters. To create a blend mask, go to your skeleton, click the COG wheel, then hover over Blend Profiles and select Add Blend Mask. We will name this blend mask ik_hand_gun.
![image](https://github.com/SneakyKittyGameDev/SKGSFExample/assets/29245429/2f50fd46-3eab-4114-a547-f40800c6d2ae)
What we want is all parts that will be for the upper body (including ik_hand_X bones) to be at a value of 1, and the lower body at a value of 0. Take ik_hand_root and put its value to 1.0, then right click and click Recursively Set Blend Scales To 1. Do the same thing on spine_01 and you are done and can save.
![image](https://github.com/SneakyKittyGameDev/SKGSFExample/assets/29245429/a910daeb-a1a8-4f6f-8554-df3871b6328c)
After making changes to your blend mask, make sure to hit Compile on your animbp as it does not seem to reflect changes on the fly.


# Animbp Overview
By default in the example project, the AnimBP uses a linked Anim Layer. If you are unsure what a linked Anim Layer was I recommend researching them as they are quite useful and you might want to use them for parts of your own system. The linked Anim Layer for the example runs all of the procedural logic. So the flow goes like this: You have your base animation such as an idle animation, this gets passed into the linked Anim Layer. The linked Anim Layer performs the procedural steps. The output of the linked Anim Layer then gets split into a layered blend per bone that separates the upper and lower body (for locomotion). Finally IK is applied, so ik_hand_gun copies the VB ik_hand_gun bone and hand_r and hand_l use two bone IK to move to the ik_hand_r and ik_hand_l bones so the hands are in the correct place. If you do not want to create the below Anim Layer and AnimBP from scratch, you can always retarget.

# Anim Layer Interface
Create a new anim layer interface and add a new Animation Layer to it. The example content calls it ALI_SKGSFExample so we will use the same name for simplicity of using the example project as a reference. In the example this layer is called SKGSFProcedurals so we will use that name.
![image](https://github.com/SneakyKittyGameDev/SKGSFExample/assets/29245429/b434a6dd-1616-4eec-b407-bddd50de09f4)

# Anim Layer
Create a new Anim Layer. Right click and hover over Animation, and select Animation Blueprint. For the Specific Skeleton, select the skeleton you want to use. For the Parent Class, select SKGShooterFrameworkAnimInstance. This is the Anim Instance that will drive the Anim Layers logic.
![image](https://github.com/SneakyKittyGameDev/SKGSFExample/assets/29245429/cab65421-aea4-42c0-bd2b-2cf5e057595f)
Open your Anim Layer and go to Class Settings at the top, then under Implemented Interfaces hit Add and select the ALI SKGSFExample.
![image](https://github.com/SneakyKittyGameDev/SKGSFExample/assets/29245429/e6a1f7c4-46d5-4ef4-acb5-fb77484cf2a2)
Now under our Animation Layers on the left hand side, we have a new Animation Layers option called SKGSFProcedurals which is the Anim Layer we added in the Anim Layer Interface. Double click to open. This is where we will add all our procedural anim graph logic from the example.
![image](https://github.com/SneakyKittyGameDev/SKGSFExample/assets/29245429/797e611b-332a-4d73-8e34-40b26645aee7)

WRITE UP FOR USE MAIN INSTANCE MONTAGE EVALUATION DATA HERE
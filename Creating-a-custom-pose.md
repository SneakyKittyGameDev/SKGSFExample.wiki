This section is for the Pose Settings of the [Procedural Anim Component](SKGProceduralAnimComponent#pose-settings). When I refer to Third Person I'm referring to either being in third person mode or looking at remote clients.\
![image](https://github.com/SneakyKittyGameDev/SKGSFExample/assets/29245429/04c4ad53-aa58-4f84-ac7a-e83c571d3c5f)

# Overview
The system is quite simple. It uses an array of poses that are based around gameplay tags where each tag represents a curve. This allows you to create an unlimited amount of poses to do whatever you want and perform them by calling a function with that tag. For example if you want to go to a pose you call PerformProceduralPose and pass in the tag you want as well as whether or not to play the exit pose. Setting the Exit Pose to true will perform the From Curve, setting it to true will perform the To Curve.\
![image](https://github.com/SneakyKittyGameDev/SKGSFExample/assets/29245429/ff968d38-7715-4bd4-8360-f81078933134)\
The pose settings have two sets of curves. The To Curve and the From Curve. The To Curve is going into the curve, such as going from Idle into High Port. The From Curve is the opposite, such as going from High Port to Idle. Additionally the To and From Curves have a First Person and Third Person Curve set. The purpose of this is so instead of being stuck playing a curve that looks good in first person but bad in third person, you can play a unique one for both to get good results in first person and third person. Additionally to aid in creating these poses, a pose customization widget was created that you can access by pressing Tab\
![image](https://github.com/SneakyKittyGameDev/SKGSFExample/assets/29245429/c806f49c-5ad0-4aa2-b448-635e3cd92349)

# Creating a New Pose
Here we will create a new pose from scratch. The idea here is I want to simply rotate the firearm to look at the chamber and when I'm done, have it go back to normal.

### Creating the Gameplay Tag
First lets create our Gameplay Tag that defines this pose. I recommend making use of datatables to help organize your tags. The Example Project has a datatable called GDT_ProceduralPoseTags and I will use that for this example. If you want to create your own, create a new data table and when prompted for which structure to use, select GameplayTagTableRow.\
![image](https://github.com/SneakyKittyGameDev/SKGSFExample/assets/29245429/0568e5ae-ae77-4e2c-b0ba-1c3018c330e2)
Once created, go to your Project Settings, Select GameplayTags, then under the Gameplay Tag Table List add a new element and select the datatable you just created. Now that it is all configured, lets create our tag. Open up your datatable and add a new tag. We will call this one ProceduralPose.LookAtChamber.\
![image](https://github.com/SneakyKittyGameDev/SKGSFExample/assets/29245429/78ad6231-8d27-462b-aa4f-7d9dd10338d3)

### Creating the Curve
To Create the curve we want to right click in our Content Browser and go to Miscellaneous, Curve, then select CurveVector. Lets duplicate this 4 times so we have 4 total curves and name them C_LookAtChamberLocation, C_LookAtChamberRotation, C_LookAtChamberLocationReturn, C_LookAtChamberRotationReturn. Now lets figure out some values. Press Play and equip your firearm you want this pose to be for and press Tab to open the Pose Customization Widget. From here you can start tweaking your values by entering them in the text box at the top. I ended up with -5, 7, and 8 for the location, -55, 30, and -45 for the rotation. These will be my end point for the location/rotation curve.\
![image](https://github.com/SneakyKittyGameDev/SKGSFExample/assets/29245429/a34f7f87-720c-4b37-96e7-63e2d1c03bde)\
Open up the C_LookAtChamberLocation curve and keyframe the XYZ at frame 0 with a value of 0.


### Configure The Pose Setting
Now we want to add this as a pose to our firearm. Lets go to our firearms ProceduralAnimComponent and locate the Pose Settings in the Details Panel. Locate the Curve Tag and set it to our LookAtChamber tag we just made.\
![image](https://github.com/SneakyKittyGameDev/SKGSFExample/assets/29245429/4c184fc9-bafb-45db-8be1-d8fcaf660a1d)

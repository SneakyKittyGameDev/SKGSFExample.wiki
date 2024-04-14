This section is for the Pose Settings of the [Procedural Anim Component](SKGProceduralAnimComponent#pose-settings). When I refer to Third Person I'm referring to either being in third person mode or looking at remote clients.\
![image](https://github.com/SneakyKittyGameDev/SKGSFExample/assets/29245429/04c4ad53-aa58-4f84-ac7a-e83c571d3c5f)

# Overview
The system is quite simple. It uses an array of poses that are based around gameplay tags where each tag represents a curve. This allows you to create an unlimited amount of poses to do whatever you want and perform them by calling a function with that tag. For example if you want to go to a pose you call PerformProceduralPose and pass in the tag you want as well as whether or not to play the exit pose. Setting the Exit Pose to true will perform the From Curve, setting it to true will perform the To Curve.\
![image](https://github.com/SneakyKittyGameDev/SKGSFExample/assets/29245429/ff968d38-7715-4bd4-8360-f81078933134)\
The pose settings have two sets of curves. The To Curve and the From Curve. The To Curve is going into the curve, such as going from Idle into High Port. The From Curve is the opposite, such as going from High Port to Idle. Additionally the To and From Curves have a First Person and Third Person Curve set. The purpose of this is so instead of being stuck playing a curve that looks good in first person but bad in third person, you can play a unique one for both to get good results in first person and third person. Additionally to aid in creating these poses, a pose customization widget was created that you can access by pressing Tab\
![image](https://github.com/SneakyKittyGameDev/SKGSFExample/assets/29245429/c806f49c-5ad0-4aa2-b448-635e3cd92349)\

# Creating a New Pose
Here we will create a new pose from scratch.
# Overview
This component is basically a LeftHandIKComponent, but since it supports left and right hand it is called OffHandIKComponent. It is meant to handle the offhand positioning and pose. This component in the example is added to the firearm, handguard, and forward grips.

## Initialize:
### Off Hand IKMesh name:
This is the name of the mesh that it reads the socket from, such as the firearm mesh component, handguard's mesh component, forward grip's mesh component names.
### Left/Right Hand IKSocket Name:
This is the name of the socket to use for the offhand to be positioned to.
### Left/Right Hand IKPose:
This is the pose to play for the offhand. Example of use is forward grips. You likely want a different pose on the offhand for vertical grips, no grip, and angled grips.
### Off Hand IKTag:
This is used for order. For example if you have a Firearm, Handguard (as attachment), and Forward grip (as attachment), it will set it up so you only use the forward grip for the offhand ik, if you remove the forward grip it will use the handguard, if you remove the handguard it will use the firearm.
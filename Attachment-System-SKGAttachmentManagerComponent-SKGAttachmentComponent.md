# Overview
This attachment system is generic and not just intended for firearms. It can be used with character customizations, or really anything that involves attaching/detaching stuff.

# SKGAttachmentManagerComponent:
This gets added to the root actor. The example of this in terms of firearm and character customization would be the firearm and or character class. The attachment manager keeps a replicated list of all the attachments that get added to it, and cleaned up when they are removed. It also has a few delegates that fire off (used by the SKGFirearmComponent class) when these things occur. Generally you wont touch this class except if your are trying to get the attachments.

# SKGAttachmentComponent:
This component is what manages the specific attachment and registers itself with the Attachment Manager.
## Initialize:
### Attach to Mesh Name:
This is the name of the mesh the attachment will be attached to when it gets added (such as the name of the firearm mesh or character mesh).
### Attach to Socket:
This is the name of the socket of the Attach to Mesh that the attachment will be attached to.
### Component Name:
This is unused, but useful in something such as a firearm customizer.
## Attachment:
### Default Attachment:
This is the attachment that will be spawned and setup upon the components creation. Leave blank if you do not want a default attachment to spawn.
### Compatible Attachments:
If left empty, any attachment is compatible for this given attachment component. It uses a array of data assets that are used to see if a specified attachment (such as Default Attachment or the corresponding TrySetupAttachment (functions) is compatible/allowed with this attachment.
### Settings:
#### Allow Client Side Modification:
If true, the client can call the attachment functions such as TrySetupAttachment, RemoveAttachment, etc. If false, they can only be called from the server.
#### AttachRules:
These are just the attachment rules to be used when running AttachTo functions.
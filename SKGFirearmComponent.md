# Overview
This component is exclusive to firearm usage and primarily acts as an interface between the other components. It gets paired with the SKGAttachmentManagerComponent as it binds to delegates on that component that fire off when attachments are added, removed, changed, etc and handles their setup so adding a SKGAttachmentManagerComponent in your class alongside the SKGFirearmComponent is mandatory.

![image](https://github.com/SneakyKittyGameDev/SKGSFExample/assets/29245429/ea97d407-f7ba-4409-a2c3-a241c577af0e)
## Initialize:
### Firearm Mesh Component Name:
The mesh component (static or skeletal) of your firearm.
### Attachment Manager Component Name:
The name of your attachment manager component.
The purpose of this component is to allow for a generic way of handling stats that is non restrictive. This component is intended to be extended by blueprint and C++ devs.

# Details Panel
![image](https://github.com/SneakyKittyGameDev/SKGSFExample/assets/29245429/6cb4e371-8ae9-4c00-9bd5-03f55ca33e38)
## Initialize
### Attachment Stats Data Asset
This is the data asset to be used that defines the stats.

# Data Asset
By default, this data asset contains values for Weight, Ergonomics, Accuracy, Vertical Recoil, Horizontal Recoil, Muzzle Velocity Percentage, and Fire Rate Change Percentage.\
The reason a data asset was used is so it can be extended in blueprint because C++ structs cannot be extended in blueprint.


# Functions
### GetAttachmentStats
This function simply returns the set [Data Asset](#attachment-stats-data-asset) of the component.
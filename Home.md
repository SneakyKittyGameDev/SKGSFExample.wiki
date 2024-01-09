# Overview
The way the components are designed, you add what you want.
### Example of above with Optics:
You give the optic a SKGProceduralAnimComponent and that allows you to use it as an aiming device. If you want to be able to control the reticle such as cycling reticles, changing brightness, night vision settings, etc, you give it a SKGOpticComponent. If you want to make this a magnified optic, you add a SKGOpticSceneCaptureComponent.
### SKGOptional Module
This module can be ignored. It is used only for AI as it implements the IAISightTargetInterface so AI can more accurately target bones for visibility rather than just the middle of the pawn.

## Things each component shares:
### Gameplay Tags:
Each component implements the GameplayTagInterface. By default is it unused, but implemented so that it can be used for those who wish to use it for something such as the Gameplay Ability System (GAS).
### Auto Call Force net Update:
Each component has this option and is enabled by default. Since this system is component driven, it is not setup to handle dormancy for you. Since dormancy can be quite complicated, I offer a simple solution that works alongside dormancy as well as lets you drastically lower the Net Update Frequency of your actors. Simply put, if your actor has a Net Update Frequency of 0.1, then it will update once every ten second. This is quite slow, but when you perform a action that requires replication such as moving an attachment down the rail, having Auto Call Force Net Update to true will trigger a replication automatically for you.

### Module List:
- SKGAnimGraphNodes
- SKGAttachment
- SKGLightLaser
- SKGMuzzle
- SKGOptic
- SKGOptional - Can be ignored
- SKGPhysicalMaterialModule
- SKGProceduralAnim
- SKGProjectile
- SKGRangeFinder
- SKGShooterFramework
- SKGShooterFrameworkCore
- SKGShooterFrameworkEditor

### Component List:
- SKGAttachmentManagerComponent
- SKGAttachmentComponent
- SKGLightLaserComponent
- SKGMuzzleComponent
- SKGOpticComponent
- SKGOpticSceneCaptureComponent
- SKGPhysicalMaterialModule
- SKGProceduralAnimComponent
- SKGOffHandIKComponent
- SKGRangeFinderComponent
- SKGAttachmentStatComponent
- SKGCharacterMovementComponent
- SKGFirearmComponent
- SKGShooterPawnComponent
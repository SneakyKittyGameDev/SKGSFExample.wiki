Handles everything an optic does: the reticle, brightness, zoom and zeroing. Add it to every optic, from a red dot to a magnified scope. On magnified optics it also drives the [SKGOpticSceneCaptureComponent](SKGOpticSceneCaptureComponent).

Set everything on the component in your optic Blueprint and leave the Data Asset fields empty. Using data assets as templates is covered in [Data Assets](Data-Assets).

![SKGOpticComponent Details panel](images/optic-component/details-panel.png)

# Settings

## Initialize
- **Auto Initialize**: Sets up the optic on Begin Play. If you turn this off, call `InitializeOpticComponent` yourself.
- **Override Component Names**: Only for setting the component names from C++. Leave off.

## Initialization Settings
- **Gameplay Tags**: Tags you can use to identify this optic in your own logic.
- **Optic Mesh Name**: Name of the optic's mesh component.
- **Optic Reticle Mesh Name**: Name of the mesh component that holds the reticle material. Use the same name as Optic Mesh Name if the reticle is on the optic mesh.
- **Is Magnifier**: Turn on for magnifiers that sit behind another optic.

![Mesh component names](images/optic-component/component-names.png)

### Quality Settings
- **Reticle Distortion Type**: Bends the reticle with the lens. Planar for red dots and holographics, Spherical for magnified optics.
- **Reticle Distortion Strength**: How strong the reticle distortion is.
- **Chromatic Aberration**: Color fringing toward the edge of the lens. 0 turns it off.
- **Lens Distortion Strength**: Magnified optics only. How much the image bends at the edge of the lens. 0 turns it off.
- **Lens Distortion Start Offset**: Where the edge distortion starts. 0 is the center of the lens, 1 is the edge.

### Magnification Settings
- **Is Magnified**: Turn on for any optic that zooms in. The rest of this group only applies when it's on.
- **Use Min Max Magnification**: Off steps through the Magnifications list. On zooms freely between Min and Max Magnification.
- **Magnifications**: The zoom levels, lowest first. A 1-8x scope might use 1, 3, 6 and 8. The optic starts on the first entry.
- **Min Magnification** / **Max Magnification**: The zoom range when Use Min Max Magnification is on. The optic starts at the minimum.
- **Magnification Curve**: Optional. Maps a zoom ring position (0 to 1) to a magnification for `SetZoomPosition`. Without it the mapping is linear.
- **Sensitivity Scale**: Aim sensitivity is divided by this while aiming through the optic. 2 halves it.
- **Smooth Zoom**: Changes magnification gradually instead of instantly.
- **Smooth Zoom Rate**: How fast smooth zoom moves, in magnification per second.
- **Smooth Zoom Speed Scaling**: 0 keeps the zoom speed the same at every magnification. 1 slows it down at higher magnification.
- **Is First Focal Plane**: On, the reticle grows as you zoom in (first focal plane). Off, it stays the same size (second focal plane).

![Magnification settings](images/optic-component/magnification-settings.png)

### Scene Capture Settings
Used in Picture in Picture mode by magnified optics with an [SKGOpticSceneCaptureComponent](SKGOpticSceneCaptureComponent).
- **Optic Scene Capture Component Name**: Name of the SKGOpticSceneCaptureComponent on the optic.
- **Is Digital**: Turn on for digital and thermal optics. The image comes from where the capture component is placed instead of following your eye.
- **Use Tick Interval**: Off uses Tick Frequency. On uses Tick Interval.
- **Tick Frequency**: How many frames to skip between captures. 0 captures every frame, 1 every other frame.
- **Tick Interval**: How many times per second to capture. 0 captures every frame.
- **Size Render Target To Lens**: Only renders the part of the screen the lens covers. Leave on for best performance.
- **Lens Coverage Margin**: Extra space around the lens. Raise it slightly if the image wraps at the edge.
- **Min Render Target Size** / **Max Render Target Size**: Limits for the render target size, in pixels.
- **Resolution Reduction Amount**: Used when Size Render Target To Lens is off. 1 renders at screen resolution, 2 at half.
- **Texture Render Target Format**: Leave at RGBA16f.
- **Composite In Post Process**: Draws the scope image in post process after the main view. This removes most of the blur from temporal anti-aliasing.
- **Post Process Composite Material**: The material used by Composite In Post Process. Use PPM_MagnifiedOpticBeforeBloom.
- **Custom Depth Stencil Value**: Stencil value used to find the lens on screen. 0 picks one for you. Don't use the night vision stencil value (25 by default).
- **Lens Plane Depth Tolerance**: Leave at the default.
- **Reticle Plane Socket Name**: Socket where the reticle is drawn. Uses S_RearLens if the socket doesn't exist.
- **Reticle Plane Forward Offset**: Moves the reticle plane forward from that socket, in cm.

### Normal Scope Settings
Used in Normal mode by magnified optics.
- **Aperture Radius**: Radius of the lens opening, in cm. Parts of the scope inside this radius are hidden so they don't block your view. Only affects materials that use MF_NormalScopeCutout. 0 turns this off.
- **Aperture Socket Name**: Socket on the optic mesh at the lens opening. Uses S_RearLens if the socket doesn't exist.
- **Aperture Forward Offset**: Moves the opening forward along the scope, in cm.
- **Zoom Post Process Material**: Draws the lens effects and the in-lens zoom. Use PPM_NormalScopeZoom. Leave empty to do all zooming with the camera.
- **In Scope Zoom Share**: How much of the zoom happens inside the lens instead of through the camera. 0 zooms only with the camera.
- **Reticle Sort Distance Offset**: Draws the reticle in front of the lens glass. Raise it if the glass covers the reticle.

### Light Transmission
- **Light Transmission**: How much light passes through the optic. 1 loses none, 0.5 loses half.
- **Night Vision Light Transmission**: Same as above, used while night vision is on.

### Field Stop Settings
The field stop is the dark ring around the scope image. Take these values from the scope's spec sheet.
- **FOV Distance**: The distance the spec sheet measures field of view at, in yards. Usually 100.
- **Low Magnification FOV** / **High Magnification FOV**: Field of view at the lowest and highest magnification, in feet.
- **Apply Manual Field Stop Data**: Turn on to enter the half angles below yourself. Off calculates them from the values above.
- **Low Magnification Field Stop Half Angle** / **High Magnification Field Stop Half Angle**: The field stop size, in degrees.
- **Field Stop Softness Angle**: How soft the edge of the ring is.

### Eye Relief Settings
Controls the eyebox: how close and how centered your eye needs to be to see through the scope. Take these values from the spec sheet.
- **Low Magnification Eye Relief** / **High Magnification Eye Relief**: Eye relief at the lowest and highest magnification, in inches.
- **Objective Lens Diameter**: Diameter of the front lens, in mm. For example 24 on an LPVO or 56 on a long range scope.
- **Use Default Exit Pupil Diameter**: On calculates the exit pupil from the objective lens diameter. Turn off if the spec sheet lists it.
- **Low Magnification Exit Pupil Diameter** / **High Magnification Exit Pupil Diameter**: Exit pupil at the lowest and highest magnification, in mm.

## Reticle Settings
- **Reticle Material Index**: The material slot on the reticle mesh that shows the reticle. It's 1 on this holographic sight and 2 on this LPVO.

![Reticle material index on the holographic sight](images/optic-component/reticle-index-holo.png)
![Reticle material index on the LPVO](images/optic-component/reticle-index-lpvo.png)

- **Supports Night Vision**: Allows switching to the night vision brightness levels.
- **Reticle Material**: The material applied to that slot. The provided reticle materials are in SKGSFCore/Materials/Optic.
- **Normal Reticle Material**: Magnified optics only. The material used in Normal mode. Required for Normal mode.
- **Reticle Textures**: The reticles you can switch between with `CycleReticle`. The optic starts on the first one.
  - **Reticle Texture**: The reticle image. The red, green and blue channels are separate parts of the reticle.
  - **Reticle Size**: Size of the reticle.
  - **Red Channel Color** / **Green Channel Color** / **Blue Channel Color**: The color for each channel.
- **Un Aimed Capture Delay**: Magnified optics only. Seconds after you stop aiming before the scope image stops updating.
- **Reticle Brightness Parameter Name**: Leave as is when using the provided materials.
- **Reticle Brightness Settings**: Brightness levels, dimmest first. The optic starts on the first.
- **Reticle Night Vision Brightness Settings**: Brightness levels used in night vision mode.
- **Weighted Blendables**: Post process materials applied to the scope image, such as thermal color palettes. Switch between them with `CycleNextWeightedBlendable`. Picture in Picture only.

![Reticle textures](images/optic-component/reticle-textures.png)

## Optic Zero Settings
Magnified optics only.
- **Adjustment Type**: MRAD or MOA turret adjustments.
- **MRAD Adjustment Amount** / **MOA Adjustment Amount**: How far one click moves the point of impact.
- **Starting Zero Settings**
  - **Start With Default Zero**: Starts with the default clicks already dialed in.
  - **Default Elevation Clicks** / **Default Windage Clicks**: The clicks to start with.
  - **Start With Random Zero**: Starts with a random number of clicks, up to the max values below in either direction.
  - **Random Max Elevation Clicks** / **Random Max Windage Clicks**: The most random clicks to start with.

![Zero settings](images/optic-component/zero-settings.png)

# Functions

## SKG Optic
- **StartedAiming** / **StoppedAiming**: Starts and stops the scope image on magnified optics. The SKGFirearmComponent and SKGShooterPawnComponent call these for you when aiming. Stop Capture Immediately skips the Un Aimed Capture Delay.
- **InitializeOpticComponent**: Sets up the optic from its settings. Called on Begin Play when Auto Initialize is on. Call it again if you change settings at runtime.
- **InitializeOpticComponentFromSettings**: Sets up the optic from the settings you pass in.
- **IsMagnifiedOptic**: Returns true if Is Magnified is on.
- **IsMagnifier**: Returns true if Is Magnifier is on.
- **GetOpticMesh** / **GetOpticReticleMesh**: Returns the optic and reticle mesh components.
- **GetOpticSceneCaptureComponent**: Returns the SKGOpticSceneCaptureComponent, if the optic has one.
- **GetPlayerCameraComponent**: Returns the player camera the optic is using.
- **SetOpticActive** / **IsOpticActive**: Set by StartedAiming and StoppedAiming. You won't normally need these.
- **SetupLocalPlayerCamera**: Finds the local player's camera. This happens automatically. Only call it for custom ownership setups.
- **GetOpticComponent**: Returns the SKGOpticComponent on an actor.

## Reticle
- **CycleReticle**: Switches to the next entry in Reticle Textures.
- **IncreaseReticleBrightness** / **DecreaseReticleBrightness**: Moves up or down the Reticle Brightness Settings. Uses the night vision levels while night vision mode is on.
- **ToggleReticleNightVisionSetting**: Switches between the normal and night vision brightness levels. Needs Supports Night Vision and at least one night vision brightness level.
- **CycleNextWeightedBlendable**: Switches to the next Weighted Blendable, such as the next thermal palette.

## Zoom
- **ZoomIn** / **ZoomOut**: Moves to the next or previous entry in Magnifications. With Use Min Max Magnification, changes the magnification by Zoom Step instead.
- **SetZoomPosition**: Sets the zoom from a ring position between 0 and 1, for example from a VR zoom dial. Needs Use Min Max Magnification.
- **GetCurrentMagnification**: The magnification the optic is set to.
- **GetInterpolatedMagnification**: The magnification right now, including smooth zoom in progress.
- **GetCurrentZoomPosition**: The zoom ring position between 0 and 1. Use with On Magnification Changed to rotate a zoom ring mesh.
- **GetMinMagnification** / **GetMaxMagnification**: The lowest and highest magnification.
- **GetMagnificationSensitivityScale**: Returns Sensitivity Scale.
- **GetCurrentMagnificationFOV**: The field of view of the scene capture. Returns 1 if there isn't one.

## Zero
Magnified optics only.
- **PointOfImpactUp** / **PointOfImpactDown** / **PointOfImpactLeft** / **PointOfImpactRight**: Moves the point of impact by the given number of clicks. Each click moves it by the Adjustment Amount, so 10 clicks at .1 MRAD is 1 mil.
- **PointOfImpactUpDownDefault** / **PointOfImpactLeftRightDefault**: Returns elevation or windage to zero. Returns how many clicks were dialed in before the reset.
- **ApplyLookAtRotationZero**: Zeroes the optic to a rotation. Normally called for you by ZeroOpticsForZeroAtLocation on the [SKGFirearmComponent](SKGFirearmComponent).
- **GetZeroRotation**: The current zero adjustment as a rotation.

## Mode
- **SetMagnifiedOpticMode** / **GetMagnifiedOpticMode**: Picture in Picture or Normal. The SKGShooterPawnComponent sets this from the player's setting, so you normally change it through the SKGShooterLocalPlayerSubsystem instead.

## Normal
- **IsNormalScopeCutoutEnabled**: True while the aperture cutout is active.
- **GetNormalScopeCutoutMeshCount**: How many meshes the cutout is applied to.
- **IsNormalScopeZoomActive**: True while the Zoom Post Process Material is active.
- **GetNormalScopeZoom**: The zoom applied inside the lens.
- **GetNormalCameraMagnification**: The zoom applied through the camera.

# Events
Bind these to update UI, play sounds or animate parts. They fire on the local client.
- **On Magnification Changed**: Every time the magnification changes, including each step of smooth zoom.
- **On Zoom Changed**: When ZoomIn, ZoomOut or SetZoomPosition changes the zoom. Zoomed In is true when zooming in.
- **On Reticle Cycled**: After CycleReticle.
- **On Reticle Brightness Changed**: After IncreaseReticleBrightness or DecreaseReticleBrightness. Was Successful is false when already at the top or bottom level.
- **On Night Vision Mode Changed**: After ToggleReticleNightVisionSetting.
- **On Point Of Impact Changed**: After any zero change, with the total elevation and windage clicks.
- **On Point Of Impact Up/Down/Left/Right Changed**: After a click in that direction.
- **On Point Of Impact Up Down Reset** / **On Point Of Impact Left Right Reset**: After returning to zero.
- **On Scene Capture State Changed**: When the scope image starts or stops.
- **On Magnified Optic Mode Changed**: When switching between Picture in Picture and Normal.

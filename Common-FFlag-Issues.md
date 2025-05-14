**This wont always resolve your problems**


## **Gray Avatars**
- This issue is caused by `DFintTextureCompositerActiveJobs` deleting it will help fix the issue


## **Blurry Icons/textures**
- This issue is caused by a bunch of diffrent possible fflags, deleting these will hopefully fix the issue:

```json
{
  "DFIntMegaReplicatorNetworkQualityProcessorUnit": "10",
  "DFFlagTextureQualityOverrideEnabled": "True",
  "FIntTextureUseACRHundredthPercent": "10000",
  "FFlagTextureUseACR3": "True",
  "DFIntTextureQualityOverride": "0",
  "FIntDebugTextureManagerSkipMips": "8"
}
```


## **Laggy Animations**
- Set `DFIntTimestepArbiterThresholdCFLThou` to 300 to help reduce minor stutters.
- if the issue persists then add this fflag
```json
{
"FIntInterpolationMaxDelayMSec": "100"
}
```

If you're still experiencing issues, try increasing the value by 15-25 units and test again.

If the problem persists, repeat the process by incrementing the value by 15-25 units each time until the issue is resolved.


## **Frame Stutters**
- Setting `DFIntMaxFrameBufferSize` to 4 can help with frame stutters, if set to under 4 then it will cause laggy animation.


## Lighting Problems
- Remove `DFFlagDebugPauseVoxelizer` if the game lighting is too bright or no lighting
- if it dosent work delete `FIntRenderShadowIntensity` and `FIntRenderShadowmapBias`
- If you got pixelated lighting remove `FFlagNewLightAttenuation`


## Weird meshes
- Could be caused by a bunch of fflags, delete these to resolve the issue:
```
FIntTerrainArraySliceSize
DFFlagDebugSkipMeshVoxelizer
DFIntCSGLevelOfDetailSwitchingDistance
DFIntCSGLevelOfDetailSwitchingDistanceL12
DFIntCSGLevelOfDetailSwitchingDistanceL23
DFIntCSGLevelOfDetailSwitchingDistanceL34
```

 
## Gray Sky
- Remove `FFlagDebugSkyGray` to restore the normal sky color.


## Black Textures
- Remove `DFIntRenderClampRoughnessMax` to fix getting weird black textures

## Rainbow Colored UI/Graphics
- Removing `FFlagDebugDisplayUnthemedInstances` will help resolve the problem


## Loadding Issue
**There are alot of stuff that could be the reason why this happens.**

- **Too much FastFlags in your FFlag list**
anything over 5kb can be issues for low end PC’s anything over 10kb can be an issue high end PC’s

- **Preloading FastFlags**
Even though preloading is supposed to help you, it may cause issues with loading times. 

- **MTU/Network Connection FastFlags**
Network FastFlags can be a problem for some people.

- **DFIntDataSenderRate value can cause issues if it is in the negatives**

- Delete `DFIntNetworkStopProducingPacketsToProcessThresholdMs`

- set `FStringGetPlayerImageDefaultTimeout` to 1 to help load faster

Explanation By Croom


## Capped fps even when you have it uncapped
If you've set a framerate limit above 60 FPS in Roblox or Froststrap/Bloxstrap but are still capped at 60, here’s what to check:

- Avoid exclusive fullscreen
If you're using Alt + Enter to go fullscreen, this may enable VSync, locking you to your monitor’s refresh rate. Try switching to windowed fullscreen.

- Laptop users: check power/performance settings
Ensure you're plugged in. Then, check Windows power settings (search “Choose a power plan” > set to High performance). Also check your device’s control software (e.g. Lenovo Vantage).

- NVIDIA GPU users: check NVIDIA Control Panel
Open Manage 3D Settings > look for Max Frame Rate and adjust or disable the cap.

Explanation by Croom
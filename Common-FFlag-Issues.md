# **Note**
**These fixes might not always work**

### **Gray Avatars**
- This issue is caused by `DFintTextureCompositerActiveJobs` deleting it will help fix the issue


### **Blurry Icons/textures**
- This issue is caused by a bunch of diffrent possible fflags, deleting these will hopefully fix the issue:

```json
{
  "FIntDebugTextureManagerSkipMips": "8",
  "DFIntTextureQualityOverride": "0",
  "DFFlagTextureQualityOverrideEnabled": "True",
  "FIntTextureUseACRHundredthPercent": "10000",
  "FFlagTextureUseACR3": "True"
}
```


### **Frame Stutters/Laggy Movements**
- Removing the `DFIntMaxFrameBufferSize` flag can help reduce minor stutters and laggy movements by other players


### Lighting Problems
- Remove `DFFlagDebugPauseVoxelizer` if the game lighting is too bright or no lighting
- if it dosent work delete `FIntRenderShadowIntensity` and `FIntRenderShadowmapBias`


### Weird meshes
- Delete any `DFIntCSGLevelOfDetailSwitchingDistance` flags to correct mesh distortion.


### Gray Sky
- Remove `FFlagDebugSkyGray` to restore the normal sky color.


### Loadding Issue
- Caused by `FStringGetPlayerImageDefaultTimeout` being set too high


# NOTE
All the explanation is mostly from stoof server


# Recommended Buffering

### FIntRakNetResendBufferArrayLength  

**Default Value: 512**  

### Make the same Buffering with network settings  

To achieve proper buffering  in Roblox, you need to ensure that the **FIntRakNetResendBufferArrayLength** value matches the buffering limit set by your system. This prevents overload of buffers

### **Step 1: Checking Your System’s Buffering Capacity**  
1. Open **Device Manager** (`Win + X` → `Device Manager`).  
2. Expand **Network Adapters** and select your active adapter.  
3. Click **Properties** → **Advanced** tab.  
4. Locate **Receive Buffers** and note its value.  

### **Step 2: Synchronizing with RakNet Resend Buffer**  
- If `Receive Buffers = 512`, your system is already synchronized with `FIntRakNetResendBufferArrayLength = 512`, ensuring Recommened buffering.    

By ensuring that both values are properly aligned, buffering remains stable, preventing issues related to Overload [BufferBloat](https://en.wikipedia.org/wiki/Bufferbloat)
, or Underload , or desynchronized resend handling in Roblox.  

If you want a clear explanation of Buffer and RakNet. The links will be below

RakNet Explanation https://github.com/facebookarchive/RakNet

Buffering Explanation https://en.wikipedia.org/wiki/Data_buffer

Explanation by Flemish


![image](https://github.com/user-attachments/assets/cb896bf7-6daf-4df5-8387-a75c8b9d8f29)


# Rendering Mode

**OpenGL:**
```json
{
  "FFlagDebugGraphicsPreferOpenGL": "True"
}
```

**Vulkan (May cause crashing):**
```json
{
  "FFlagDebugGraphicsPreferVulkan": "True"
}
```

**DirectX 10 (May help with performance on older systems):**
```json
{
  "FFlagDebugGraphicsPreferD3D11FL10": "True"
}
```

**DirectX 11 (Roblox's default renderer):**
```json
{
  "FFlagDebugGraphicsPreferD3D11": "True"
}
```

**Metal (For macOS only):**
```json
{
  "FFlagDebugGraphicsPreferMetal": "True"
}
```

**Note:** You will NOT be able to do `alt + enter` while using Vulkan or OpenGL, you will also NOT be able to using ‘future/unified’ lightning on directx 10

Explanation by 5070


# Override Graphic Level

### DFIntDebugFRMQualityLevelOverride

this fastflag will cap your graphic settings at 1 (u can change the 1 to any other graphic level u want it to always be on) and to get the render distance issue solved u just go to settings, graphics, and put the bar to the highest one u can make it, after that ur render distance issue will be solved, only your render distance will be effected nothing else even your textures it wont be effected.

![image](https://github.com/user-attachments/assets/42c6e5c9-c934-49da-a1f7-e511035b8262)


Explanation by EpikFailure


# Texture Skipping

### FIntDebugTextureManagerSkipMips

This will lower the quality of every textures even custom textures like in roblox bedwars

Makes icons Blurry

1 good texture but a little blurry stuff

2 low quality

3 - 4 grey texture and blurry icons

5-8 grey textures and removes some icons

what the values do could change depending on your pc
Explanation by meddsam


# Disable full-screen title bar

### FIntFullscreenTitleBarTriggerDelayMillis

This will prevents the gray title bar that appears when in full screen and putting your cursor at the top from showing

![image](https://github.com/user-attachments/assets/d1ee8538-fdab-41bf-bad3-8bbb3ebb78e4)

Explanation by meddsam

# Disable Telemetry




In Roblox, telemetry is the process of automatically collecting data about how the game or platform is being used and sending it back to Roblox’s servers. This data can include things like how long you play, which games you visit, performance information (like lag or crashes), and how certain features are used. Developers of Roblox games can also use their own telemetry to understand how players interact with their games.

The goal of telemetry in Roblox is to help improve the overall experience. It allows both Roblox and game creators to detect bugs, optimize performance, and make better decisions about future updates based on how people actually play.

When you disable telemetry, Roblox stops collecting and sending some of that usage data. This can increase your privacy and reduce background network activity. However, it also means Roblox may have a harder time detecting issues specific to your device or improving your experience. Game developers might also miss out on useful insights that could help them fix bugs or balance gameplay.

Explanation by meddsam

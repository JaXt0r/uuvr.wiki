Welcome to the uuvr wiki!

# Dumping some ideas in here.

## First versions where xyz is supported:
* 5.4 - Unity Version which supports VR (and we have assetmanager.enabledVRDevices to use)
* 5.4.6 - SteamVR is released for Unity (Until SteamVR version 2.6.1, then newer Unity versions are supported only. https://web.archive.org/web/20201204092652/https://assetstore.unity.com/packages/tools/integration/steamvr-plugin-32647)
* 2018.1 - UnityEngine.VRModule.dll is in Managed folder shared by game. Before that, namespace isn't named in documentation.
* 2021.3 - IL2CPP arrives (first time mentioned at https://docs.unity3d.com/2021.3/Documentation/Manual/IL2CPP.html )




## Games and tests

| Version | Game | Status |
| - | - | - |
| 5.4.3p3 (Mono) | Yooka-Laylee | First Unity minor version (5.4.x) which supports VR. SteamVR is officially not yet released for it (Starting with 5.4.6). HMD Projection works partially (didn't test in detail). Input system: Rewired (not Input.GetButton()). |


## Unity version - special needs

### Unity 5.4.3p3 (Yooka-Laylee)
* No UnityEngine.VRModule.dll exists so far.
* Need to compile against stripped UnityEngine.dll from this version.
* SteamVR version 2.6.1 needed (newer versions are referencing UnityEngine.XR namespace which is included in UnityEngine.VRModule.dll earliest)




# System architecture

As we want to support a wide range of Unity and versions, we need to enhance our system architecture to keep up with complexity.

This is:
1. Multiple Unity versions might need different ways on how to set a feature
2. Unity changed .net version usage over years (.net35, .net47, .net60)
3. Unity has two backends being used: Mono + IL2CPP
4. Different Unity versions are compatible with different 3rd party dependencies (e.g., SteamVR unity package)
5. Additional 3rd party frameworks used by a game, might need special handling (e.g., Rewired)


The following dll loading structure will handle each case:
```
/
├─ UUVR.Patcher/        # Execute pre-runtime logic like copying XR dlls into Unity Plugin folder.
├─ UUVR.Loader/         # Load implementations based on Unity version and backend
├─ UUVR.Implementation/ # Implementation of general and Unity specific code.
|  ├─ namespace UUVR.Core
|  ├─ namespace UUVR.Camera
|  ├─ namespace UUVR.Input
|  ├─ namespace UUVR.Util
|  ├─ ...
```

Based on Unity version and backend needs, we will have the following DLLs compiled:
```
patcher/
├─ UUVR
|  ├─ UUVR.Patcher.dll                     # Possibility to copy different .dlls for general XR additiona to Unity's Plugins/ folder.
plugins/
├─ UUVR
│  ├─ UUVR.Loader.Mono.dll                 # Contains general BepInEx plugin logic (different for each backend type)
│  ├─ UUVR.Loader.IL2CPP.dll
│  ├─ implementations
│  │  ├─ UUVR.Implementation.Mono.5.dll    # Unity version + backend specific compilations
│  │  ├─ UUVR.Implementation.Mono.2019.dll
│  │  ├─ UUVR.Implementation.Mono.2019.dll
│  │  ├─ UUVR.Implementation.Mono.6.dll
│  │  ├─ UUVR.Implementation.IL2CPP.6.dll
│  ├─ support
│  │  ├─ UUVR.SteamVR.2.6.1.dll            # Unity 5.4-5.6 needs a different SteamVR version.
│  │  ├─ UUVR.SteamVR.latest.dll
```
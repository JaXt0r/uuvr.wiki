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
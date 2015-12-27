
### 1) Download the UnityPackage 

[**Realtime for Unity3d**](https://github.com/NVentimiglia/Realtime-Unity3d/raw/master/RealtimeForUnity.unitypackage)


### 2) Unpack the UnityPackage 

For more information on unity packages, please visit the [official documentation](http://docs.unity3d.com/Manual/AssetPackages.html).

### 3) Review the package

Once unpacked, you will find a number of scripts and plugins in your project under the /Realtime/ folder. Lets review the package hierarchy.

- **Assets**
  - **Realtime** Plugin Root
    - **Demo** Demo scenes and scripts
    - **Lobby** A lobby system featuring user presence, chat, rpcs, and room discovery
    - **Ortc** The core messaging client
       - **Internal** Internal scripts for the core messaging client
    - **Plugins** Native plugins
       - **x86** Android x86 plugins
       - **armeabi-v7a** Android armeabi plugins
       - **IOS** Native IOS plugins

**The Demo, and Lobby folders require Unity 5.3.1**, please remove for backwards compatibility. FYI, the dependency is the 5.3 JsonUtility. This can easily be replaced with another Json serializer such as JSON.NET.
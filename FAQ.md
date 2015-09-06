### 1. Does this code work with mobile VR i.e. GearVR and GoogleCardboard?
    
That it does and in fact, I think it is the better use case of Navi, since both those platforms lack a solid input solution. Just make sure that both devices are connected to the same local network. 
***


### 2. I don't have access to a local network connection where I am (i.e. I am demoing on the road). Does that mean I cannot use Navi?

If one of your devices is an Android, it is capable of broadcasting a mobile hotspot (Settings > More Network Connections > Mobile Hotspot). If you connect the other device to this mobile hotspot, Navi will be able to automatically connect the devices.
***


### 3. This project is awesome and I would love to use it in my current project! How do I get access to the data from the mobile device?
    
Thanks for the support and great question. To access the rotational and positional data, you can get access to the static Transform DeviceLocation in [NaviDeviceLocation.cs](https://github.com/vmohan7/Navi/blob/master/NaviSDK/Assets/NaviSDK%20Scripts/NaviDeviceLocation.cs). For touch and gesture input, you can register for the events you are interested in from the [TouchManager](https://github.com/vmohan7/Navi/blob/master/NaviSDK/Assets/NaviSDK%20Scripts/TouchManager.cs) and [GestureManager](https://github.com/vmohan7/Navi/blob/master/NaviSDK/Assets/NaviSDK%20Scripts/GestureManager.cs).
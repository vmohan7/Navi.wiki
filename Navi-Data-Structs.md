All these data structures are used to serialize data into byte buffers to be sent using the Unity 5 Transport Layer API. 

They are serialized using the BinaryFormatter. Here is example code from [NaviMobile/Assets/NaviMobileScripts/NaviMobileManager.cs](https://github.com/vmohan7/Navi/blob/master/NaviMobile/Assets/NaviMobileScripts/NaviMobileManager.cs) that shows how to serialize it. 

    byte[] buffer = new byte[BUFFER_SIZE];
    Stream stream = new MemoryStream(buffer);
    BinaryFormatter formatter = new BinaryFormatter();
    PoseSerializer pose = new PoseSerializer();
    pose.Fill(TransformManagerInterface.Instance.transform.position, 
              TransformManagerInterface.Instance.transform.rotation);
    formatter.Serialize(stream, pose);

Here is example code from [NaviSDK/Assets/NaviSDK Scripts/NaviConnectionSDK.cs](https://github.com/vmohan7/Navi/blob/master/NaviSDK/Assets/NaviSDK%20Scripts/NaviConnectionSDK.cs) that deserialize the binary format. 

    BinaryFormatter formatter = new BinaryFormatter();
    PoseSerializer poseData = (PoseSerializer) formatter.Deserialize(stream);`

1. [PoseSerializer](https://github.com/vmohan7/Navi/blob/master/NaviSDK/Assets/NaviDataStructs/PoseSerializer.cs)

    This struct serializes the rotation and position data into a Quaternion and Vector3, respectively. Use the Fill method to put a Quaternion and Vector3 data into the struct. This data can then be retrieved using the V3 and Q variables. 

2. [RPCSerializer](https://github.com/vmohan7/Navi/blob/master/NaviSDK/Assets/NaviDataStructs/RPCSerializer.cs)

    This struct is a very generic wrapper struct for sending RPC commands. The string is an identifier for the receiving side to know what to do. The object[] args is a generic wrapper for any data you would like to pass in this call. It is currently used to send both device size as well as touch input. 

3. [TouchSerializer](https://github.com/vmohan7/Navi/blob/master/NaviSDK/Assets/NaviDataStructs/TouchSerializer.cs)

    This struct serializes the touch input from the mobile device. This includes position, what type of touch, which finger touched, and how many consecutive taps have been made. Since we cannot send phase information directly, we have to represent a phase as an integer and send that information over the network. This will then be converted back into a phase in the [TouchManager](https://github.com/vmohan7/Navi/blob/master/NaviSDK/Assets/NaviSDK%20Scripts/TouchManager.cs). 
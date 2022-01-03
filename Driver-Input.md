The driver uses a string consisting one or more keys (represented as one or more characters) and a value for each key.

The list of keys are specified below, along a description of what they encode for (note quotation marks **are not** included for keys):

    "A"  whole thumb curl (default curl value for thumb joints) - scalar
    "B"  whole index curl (default curl value for index joints) - scalar
    "C"  whole middle curl (default curl value for middle joints) - scalar
    "D"  whole ring curl (default curl value for ring joints) - scalar
    "E"  whole pinky curl (default curl value for pinky joints) - scalar

    "(AAA)" thumb joint 0 - scalar
    "(AAB)" thumb joint 1 - scalar
    "(AAC)" thumb joint 2 - scalar
    "(AAD)" thumb joint 3 - scalar
    "(BAA)" index joint 0 - scalar
    "(BAB)" index joint 1 - scalar
    "(BAC)" index joint 2 - scalar
    "(BAD)" index joint 3 - scalar
    "(CAA)" middle joint 0 - scalar
    "(CAB)" middle joint 1 - scalar
    "(CAC)" middle joint 2 - scalar
    "(CAD)" middle joint 3 - scalar
    "(DAA)" ring joint 0 - scalar
    "(DAB)" ring joint 1 - scalar
    "(DAC)" ring joint 2 - scalar
    "(DAD)" ring joint 3 - scalar
    "(EAA)" pinky joint 0 - scalar
    "(EAB)" pinky joint 1 - scalar
    "(EAC)" pinky joint 2 - scalar
    "(EAD)" pinky joint 3 - scalar

    "(AB)"  whole thumb splay - scalar
    "(BB)"  whole index splay - scalar
    "(CB)"  whole middle splay - scalar
    "(DB)"  whole ring splay - scalar
    "(EB)"  whole pinky splay - scalar

    "F" joystick x component - scalar
    "G" joystick y component - scalar
    "H" joystick button - boolean

    "I" trigger button - boolean
    "J" A button - boolean
    "K" B button - boolean

    "L" grab - boolean
    "M" pinch - boolean

    "N" system button (opens SteamVR menu) - boolean

    "O" calibration button - boolean

Brackets around the keys are required if the key contains multiple characters.

A specific packet does not have to contain all of the keys, and the driver will only update **scalar** inputs for keys that appear in the packet (more on boolean inputs below).

If a key encodes for a boolean value, a **value** does not have to be specified with the key in order to set it to true, but the value will be set to false if the **key** does not appear in the packet.

For example, a packet may look like: `A256B110C0D1023IJ`

# Finger Input
All finger inputs (splay and curl + joint curls) are scalar values. They range from 0 to the max analog value. This value is set in the settings file, or in steamvr.vrsettings when using the UI that ships with the driver on Steam.

For splay, half the max analog value is set as the finger being straight, without any splay, and decreasing towards 0 is splaying the finger to the left. The maximum value is 10 degrees, but can be changed. Please open a PR, or discuss with us if you want to change this.

If a curl of a joint is not specified, the curl for the whole hand is used. If your hardware does not need to utilise mutliple joints, just provide the curl of the whole finger, using the single character keys (A,B,C,D,E), and all joints will be updated.

`<finger> joint 0` encodes for the bend at the metacarpophalangeal joint  
`<finger> joint 1` encodes for the bend at the proximal interphalangeal joint  
`<finger> joint 2` encodes for the bend at the distal interphalangeal joint  

![Joint image](https://cdn.shopify.com/s/files/1/0011/7958/2517/files/finger-joint-pain-anatomy-diagram.jpg?v=1528750590)

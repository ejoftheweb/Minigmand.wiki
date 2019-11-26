Minigma(nd) is being developed for use in an app/server combination, the app running on an Android user-device and an associated web server application running on a web server (probably in the cloud). Communication between the two parts is implementation-specific but most reliably as UTF-8 text.  Up to you whether you use JSON, xml, whatever works in your application. 

Code-wise, you need to include the relevant Minigma(nd) libraries in your device-app and your server-app. 

Your users need to generate Lock-and-Key pairs. These are OpenPGP public/private keys and can be exported for use in other applications; you can also instantiate Minigma(nd) Locks and Keys from existing OpenPGP keyrings saved as Ascii-Armored text files. 

User Keys should *never* be serialized off the user-device except as part of a backup, and *never* to the cloud. Conversely, Locks **should** be stored on the cloud service (and probably more widely on public key-servers). Implement the Lockstore interface in your server application. (as well as on the device, using the AndroidLockstore class)
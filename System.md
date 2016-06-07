System tab consists of two blocks:
Location and MyController

# **Location**

Specify where your mycontroller is located on the face of the earth ,... specify the Latitude and Longitude.
You can retrieve these values from browsing your location in eg. Google earth.
OR 
Click the 'Update' button to get a location that your browser guesses ( also pretty good).

Click 'Edit' to modify the values, hit 'save' to store the new values.

# **MyController**

Without explaining the obvious,... some interesting settings that you may want to adjust while setting up your Mycontroller

_Resources logs level_ => to enable higher debugging level for node communication you may want to increase this value to 'Trace'.
just beware that this will increase the load on your system and increases the amount of write access to your disk (important when using eq Raspberry with SD card).

_Nodes alive check interval _=> specifies how frequently MyController will request a heartbeat from each node.


***

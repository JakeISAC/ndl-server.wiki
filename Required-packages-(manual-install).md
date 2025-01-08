These libraries should install without any problems.
```
pip3 install loguru cassandra-driver pillow numpy paho-mqtt
```

Here, in order to actually install this library, you will first need to install `Cmake` and `build-essential` like tools, so `gcc` in general.
```
pip3 install face-recognition
```
*Note: Even though it rarely happens on some systems, `setuptools` were not installed causing the `face-recognition` library to fail to access the API*

Here, I give it separately because it will take a moment to install.
```
pip3 install opencv-python
```

Finally, if you are using Raspberry Pi and its camera module, please also install `Picamer2` library.
```
pip3 install picamera2
```

--- 

**Note**

Don't worry if the process takes some time, especially on limited systems such as Raspberry Pi.
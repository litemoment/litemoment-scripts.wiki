# Lite Markers

Supported devices to mark highlight on timeline in real time

## Lite Button Clicker (wearable iot hardware, $)
   - [Sync Lites](https://www.youtube.com/watch?v=5E7Kuq2Ddmg)
   - [Long Recording and Click Lites Button](https://youtu.be/shwZkDVd3Sw)

When recording with REOCAM, Phone recording is optional, you can just use phone for lites upload.

## webapp.litemoment.com (Web Service, Free)
   - [webapp howto](https://www.youtube.com/watch?v=GRSLn9p5Zzw)

## litemoment watch party (Phone App, Free)
   - [App-Lite Markers howto](https://www.youtube.com/watch?v=M1ahCQhQEo0)

## Termux Widget (Phone Widget, Free)


## Flic 2 (3rd party iot hardware, $)
Flic Smart Button Official Website: [www.flic.io](http://www.flic.io/)

Download and install the Flic app on iOS and Android, follow the instructions on the official website to set up the connection. You will see the button in the Flic App under Phone Tab.

For iOS, download "Base64 Encoder Decoder" by Ahmad Sattar (contains ads).
For Android, download "Base64 Encoder/Decoder" by Michael Mykhailyk (ad-free).
Or use [base64encode.org](http://base64encode.org) for online base64 encoding

Register as a user at [webapp.litemoment.com](http://webapp.litemoment.com/), remember the username and password you just registered.

Encode your "user:password" string using base64, and put "Basic"+space at beginning to get the 
Authorization String, for example "publite:publite" becomes:
Basic cHVibGl0ZTpwdWJsaXRl

Configure click action as below:

Body text:

eventType=LITE&eventTS=0&devTS=0&devSN=FLIC0313&batLevel=0&evtSource=0&evtCount=0

You can use LITE,VAR,HADD types for single click, double click and hold Flic 2 actions

![Screenshot_20230313-111700](https://github.com/litemoment/litemoment-scripts/assets/1862669/86218dd1-7bdd-4a9b-bc2c-2da662e93f7b)


## Bluetooth Remote Shutter (Hardware, Cheap $)

Litemoment Watch Party (Phone App) supports highlight marking filming with generic Bluetooth remote shutters. Such Bluetooth remote control device are very affordable, making them suitable for coaches or parents who watch and record games simultaneously. Please pair the button with the iPhone before using. Choose your desired perspective and record using our app. It's recommended to place the phone on a tripod for stable recording throughout the game. When a moment you wish to save occurs, press the Bluetooth remote control button. A prompt will appear on the screen, indicating a successful mark.
![WechatIMG71](https://github.com/litemoment/litemoment-scripts/assets/1862669/4b506e6b-cacc-40cf-85a0-e13e154d314c)
![IMG_0142](https://github.com/litemoment/litemoment-scripts/assets/1862669/a7cd6933-980c-4835-9525-9810f0f8336b)



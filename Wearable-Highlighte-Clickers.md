# Wearable Lite Clickers (Mark highlight during match)

## Option1: Lite Button Clicker (wearable iot hardware by litemoment, $)
   - [Sync Lites](https://www.youtube.com/watch?v=5E7Kuq2Ddmg)
   - [Long Recording and Click Lites Button](https://youtu.be/shwZkDVd3Sw)

## Option 2: webapp.litemoment.com (Web Service, Free)
   - [webapp howto](https://www.youtube.com/watch?v=GRSLn9p5Zzw)

## Option 3: litemoment NX app (Phone App, Free)
   - [Clicker/Agent mode screen button]


## Option 4: Flic 2 (3rd party iot hardware, $)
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




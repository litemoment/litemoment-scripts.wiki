# Live Streaming to RTMP Server: YouTube, Facebook, Twitch  

## Connect Your Mobile to the Camera via WiFi or USB Tethering  

Depending on your camera model, follow the respective instructions to establish a connection:  
- [[REOCAM‐WiFi 2025]]  
- [[REOCAM‐POE 2024 or Earlier]]  

## YouTube Channel Setup  

Before starting the live stream, ensure you have your **Stream Key** ready. Follow these steps:  

1. **Go to [YouTube Studio](https://studio.youtube.com/)**  
2. **Click "+Create" and select "Go Live"**  
![Youtube-2-Studio](https://github.com/user-attachments/assets/7a8b0f6c-2e12-40dc-b15d-9551d5d99417)

3. **Copy your Stream URL and Stream Key**  
![Youtube-4-StreamKey](https://github.com/user-attachments/assets/8630cc9d-9f10-4c4b-843c-58797a318583)


## App Setup  

1. **Find REOCAM Host**  
   - Enter your REOCAM account details and click **Find REOCAM Host**.  
   - The host should be detected and filled in automatically.  

2. **Enter YouTube Stream Details**  
   - Paste the **Stream URL** and **Stream Key**.  
   - Click **Start** to begin streaming!  

![App-live-stream-youtube](https://github.com/user-attachments/assets/3c475271-1b99-4a5e-8ab8-d5f4a049c467)

## Important Streaming Tips  

- Use a **power bank** to prevent battery drain. (The OTG Ethernet Adapter from shopping list has charging port)
- Avoid **overheating** by keeping the device well-ventilated.  
- **DO NOT** lock the mobile screen while streaming.  (Enable Developer Mode, then turn on Stay Awake while charging)
- **MAKE SURE** you have unlimited LTE data plan to avoid sky high billing from carrier.
- Live stream quality can reach 1920, but it's limited by your uplink speed.

<!--

## This is work in progress tutorial, still missing good software to make it easy to use.

**Note: This is Android ONLY, v11 minimal for ethernet tethering**

**Requirement:  Type C to Ethernet Adapter**

Item 8 From DIY Soports Camera Shopping List
   - [Type C to Ethernet Adapter](https://www.amazon.com/gp/product/B0C3GHBLB6/)

## RTSP Live Stream

Follow this tutorial:
[https://reolink.com/blog/stream-ip-camera-to-youtube/](https://reolink.com/blog/stream-ip-camera-to-youtube/)

Tips:
1. Connect Reolink camera with Ethernet cable and power on, in Android-Settings-Networking-Turn on "Ethernet Tethering"

2. You can get the IP address of camera from Reolink mobile app, construct your own URLS like:
* rtsp://user:pass@192.168.1.60:554/h264Preview_01_sub (fluent stream)
* rtsp://user:pass@192.168.1.60:554/h264Preview_01_main (clear stream)
* And config MBS rtsp input

3. Use "MBS Studio" Android app instead of OBS Studio, setup YouTube stream key

![MBS-Studio](https://github.com/litemoment/litemoment-scripts/assets/1862669/3069d6dd-bc31-45fb-8bf6-51a53674442c)

Issues:
* You will still have to use YouTube desktop UI to check streaming status and get URL
* Still haven't tested throughly for streaming quality

## Android Screen Live Stream

Use Reolink android app to show live on phone screen

[Cast Screen to YouTube Live](https://support.google.com/youtube/answer/9228390?hl=en&co=GENIE.Platform%3DAndroid)

-->


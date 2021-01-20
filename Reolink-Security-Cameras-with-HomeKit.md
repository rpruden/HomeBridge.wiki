# Reolink Security Cameras with HomeKit
## Pre-Requisites
This is just a quick post showing how to setup Reolink cameras for use in HomeKit. Your mileage may vary depending on camera models and other factors. I will likely add this to Github so that I can keep the guide up to date. 

In order to get Reolink Security Cameras to work properly with HomeKit you will need the following;

1.	An always on Apple Device at home to work as your hub.
*       Apple TV
*       HomePod
*       iPad or iPhone that are ALWAYS HOME
2.	Homebridge Device
*       DIY, This can be installed on a Raspberry Pi, Windows, Macos, and various Linux devices.
*       HOOBS
*       Home Assistant Blue
3.	HomeBridge Plugin
*       Camera FFmpeg plugin
4.	A Reolink device which supports RTSP streams (most of them do)
*       The NVR is best because you can access all cameras using the came connection information


I will not go into detail about how to setup a Homebridge device, but there is a lot of information that can be found here; https://homebridge.io or https://github.com/homebridge/homebridge. You can also get pre-configured devices from https://hoobs.org. If you lack the technical knowledge to install or configure a Raspberry Pi, you should choose the HOOBS option and just purchase one.

## Getting Started
To get started, you will need an installation of homebridge with the UI configured that you can login to.

Once you login, you should see a status screen along with a QR code for adding the home Bridge to HomeKit. You do not need to add the HomeBridge device to Homekit just yet.

You should start by clicking on the plugins tab and searching for the plugin named, “Homebridge Camera FFmpeg”. Install that plugin and re-boot as necessary if required.

Once the system is re-booted and you have logged back into the web interface, you should go back to the plugins tab and look at the settings for the Homebridge Camera FFmpeg plugin.

In order to configure your cameras you will need to collect a few pieces of information first. You will need the following;

1.	IP address of your cameras or NVR
2.	Username of your cameras or NVR
3.	Password of your cameras or NVR

With that you will click the button to add a camera. Provide a name for the camera and use the following string as the video source. Make sure to replace the IP address, username, and password with valid information for your setup. The below URL is what I am using with the RLN8-410 NVR.

`-re -i rtmp://IPADDRESS/bcs/channel0_main.bcs?channel=0&stream=0&user=USERNAME&password=PASSWORD`

For the still image source you will use a similar but different URL.

`-i http://IPADDRESS/cgi-bin/api.cgi?cmd=Snap&channel=0&rs=wuuPhkmUCeI9WG7C&user=USERNAME&password=PASSWORD`

Check the box for Enable Audio if you want to pass that through as well.

The branding section is optional. It just determines what brand/serial/model number the devices show up as in HomeKit.

The Video Output section should match the specs of your particular cameras. In my case I set the following;

Unbridge Camera: Unchecked (I have not experimented with this feature)
Max Concurrent Streams: 8
Maximum Width: 2560
Maximum Height: 1440
Maximim Framerate: 30
Maximum Bitrate: 6144
Force Maximums: Unchecked (I have not experimented with this feature)

The Advanced Section should be set as follows for a Raspberry Pi.

Video Codec: h264_omx
Packet Size: 1316
Video Stream: 0:2
Audio Stream: blank
Encoder Options” -preset ultrafast -tune zerolatency

From there you will just repeat the same steps for each camera. If using individual cameras, you should update the IP address, username, and password for the URL’s that are used. If you are using an NVR, you will update the Channel number in the URL. 0 = Channel 1, 1 = Channel 2, etc. There are TWO places to update the channel on the NVR URL and 1 place to update it on the Still Image source URL.

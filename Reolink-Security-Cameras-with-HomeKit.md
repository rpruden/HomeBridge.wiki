# Reolink Security Cameras with HomeKit
## Pre-Requisites
This is just a quick post showing how to setup Reolink cameras for use in HomeKit. Your mileage may vary depending on camera models and other factors. I will try to keep this guide up to date.

In order to get Reolink Security Cameras to work properly with HomeKit you will need the following;

* An always on Apple Device at home to work as your hub.
     *  Apple TV
     * HomePod
     * iPad or iPhone that are ALWAYS HOME
* Homebridge Device
     * DIY, This can be installed on a Raspberry Pi, Windows, Macos, and various Linux devices.
     * HOOBS (https://hoobs.org)
     * Home Assistant Blue (https://www.home-assistant.io/blue/)
* HomeBridge Plugin
     * Camera FFmpeg plugin
* A Reolink device which supports RTMP streams (most of them do)
     * An NVR is best because you can access all cameras using the came connection information


I will not go into detail about how to setup a Homebridge device, but there is a lot of information that can be found here; https://homebridge.io or here; https://github.com/homebridge/homebridge. You can also get pre-configured devices from Hoobs or HomeAssistant blue. I have not personally used either of those devices though. If you lack the technical knowledge to install or configure a Raspberry Pi, you should choose one of the pre-configured options above.

## Getting Started
To get started, you will need an installation of homebridge with the UI configured.

Once you login, you should see a status screen along with a QR code for adding the home Bridge to HomeKit. You do not need to add the HomeBridge device to Homekit just yet, but if you already have it added that is ok.

You should start by clicking on the plugins tab and searching for the plugin named, “Homebridge Camera FFmpeg”. Install that plugin and re-boot as necessary if required.

Once the system is re-booted and you have logged back into the web interface, you should go back to the plugins tab and look at the settings for the Homebridge Camera FFmpeg plugin.

In order to configure your cameras you will need to collect a few pieces of information first. You will need the following;

1.	IP address of your cameras or NVR
2.	Username of your cameras or NVR
3.	Password of your cameras or NVR

## Cameras
From the settings menu of the **Homebridge Camera FFmpeg Plugin**, you will click the button to add a camera. Provide a name for the camera and set a video source and still image source. The URL's below are the ones that work for me with the RLN8-410 NVR. Make sure to replace the IP address, username, and password with valid information for your setup.

* Name: Front Door (This is an example)
* Video Source: `-re -i rtmp://IPADDRESS/bcs/channel0_main.bcs?channel=0&stream=0&user=USERNAME&password=PASSWORD`
* Still Image Source: `-i http://IPADDRESS/cgi-bin/api.cgi?cmd=Snap&channel=0&rs=wuuPhkmUCeI9WG7C&user=USERNAME&password=PASSWORD`

Check the box for Enable Audio if you want to pass that through as well.

Note: `Using the RTMP URL is important for the video. You can also use an RTSP URL but I have had noticeably worse quality when doing so.`

### Branding
The branding section is optional. It just determines what brand/serial/model number the devices show up as in HomeKit.

### Video Output
_UPDATED_
The Video Output section should match the specs of your particular cameras or can be left blank. I have found that the most important detail for having the video appear clear and crisp is to have a high maximum bitrate. Unfortunately Homekit does not request video using the maximums unless you check the box to "Force Maximums".

While experimenting with this, I have found that if I specify any resolution higher than 1920x1080 while forcing maximums, the stream will fail to load. What I have done instead is leave the Width and Height blank so that HomeKit can choose the resolution on its own (it will choose 720). I set the frame-rate to 0 which uses the setting assigned to the camera in the Reolink settings, then I set a higher bitrate of 2048 and checked the box to force maximums. This results in me getting a higher bitrate, high frame-rate, 720p stream to the HomeKit app that looks smooth and clear.

In my case my settings look like this;

* Unbridge Camera: Unchecked (I have not experimented with this feature)
* Max Concurrent Streams: 8
* Maximum Width: blank (will show a default grayed out value when blanked out)
* Maximum Height: blank (will show a default grayed out value when blanked out)
* Maximim Framerate: 0
* Maximum Bitrate: 2048
* Force Maximums: Checked

### Advanced
The Advanced Section should be set as follows for a Raspberry Pi.

* Video Codec: libx264
*     I previously used h264_omx. It works well for Raspberry Pi, except it doesn't support video streams larger than 1080p
*     I have had better luck using libx264. The streams load faster and support higher resolutions.
* Packet Size: 1316
* Video Stream: blank
* Audio Stream: blank
* Encoder Options” -preset ultrafast -tune zerolatency

### Automation
This section is not required or covered in this guide.

### Additional Cameras
From there you will just repeat the same steps for each camera. If using individual cameras, you should update the IP address, username, and password for the URL’s that are used. If you are using an NVR, you will update the Channel number in the URL. 0 = Channel 1, 1 = Channel 2, etc. There are TWO places to update the channel on the NVR URL and 1 place to update it on the Still Image source URL.

## Motion Detection
Motion detection is not a feature that works or is passed through directly from the cameras. I have been able to work around this by running an SMTP server on the Raspberry Pi that sends HTTP Posts to the Doorbell/Motion sensors in the Homebridge Camera FFmpeg plugin. I borrowed code from [https://github.com/Zingle/smtp2http](https://github.com/Zingle/smtp2http) and was able to modify the code with help from a friend of mine. You can find the current fork of this project at, [https://github.com/rpruden/smtp2http](https://github.com/rpruden/smtp2http).

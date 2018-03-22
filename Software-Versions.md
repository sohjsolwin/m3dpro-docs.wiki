# M3D Software and Known Issues

- [Official Link](https://support.printm3d.com/053573-M3D-Pro-Downloads)
- [Main Software page W/ Instructions](https://support.printm3d.com/760750-Download-and-Install-the-M3D-Software)
- [All Versions Dropbox Link](https://www.dropbox.com/sh/6qnlmq0d3zusyj2/AAD048ZcHaxbEKL5fn2W3Rx0a?dl=0)
---
## Mac
There are several known issues with Macs in general right now, largely stemming from beta software outside of M3D's control. 
Common workarounds and info can be found here: [MacOS-Common-Info](MacOS-Common-Info)
### Version 1.8.1.0 (_Recommended_) (_Latest_)
---
## Linux
Properly installing Mono is a critical part of running the software on linux. 

### Version 1.8.1.0 (_Recommended_) (_Latest_)
---
## Windows
### Version 1.8.0.0 (_Recommended_)
1.8.0.0 is the current recommended version (and the default displayed on the site). Newer versions are available, but many users have experienced issues with the power recovery (mentioned below).

### Version 1.8.3.0 (_Latest_)
#### Notes
- v1.8.3.0 has faster SD loading than v1.8.0.0 
- Has a potential for the printer stopping mid print (due to power recovery being over sensitive)

#### How to disable power recovery feature
1. Open spooler Windows 10
    1. The spooler is found in the bottom right corner of your screen on the start bar
    1. Click on the blue M it may be hidden behind the ^ (Caret) symbol
    1. An additional window will pop up but sometimes it gets placed behind other windows it says **M3D Print Spooler** at the top
    1. Click on View
    1. Click on Show Advanced Settings
1. [**In spooler**] Click Control This Printer
1. Type M1405 into the bar below "Manual Insert G-Code" before beginning a print (disables power recovery)
    - Keep in mind if an actual power outage does happen it wont recover
    - G-Code stays active until the printer is power cycled.
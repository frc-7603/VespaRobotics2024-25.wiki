# Ports
**RIO Port:**
* Input voltage: 4.5-19V
* Intended for NI roboRIO connection
* Speed: 10/100 Mbps

**AUX1 Port:**
* PoE passthrough (Switch on bottom)
* Suitable for PI, RIO, camera, switch, etc.
* Speed: 10/100 Mbps

**AUX2 Port:**
* PoE passthrough (Switch on bottom)
* Suitable for PI, RIO, camera, switch, etc.
* Speed: 10/100 Mbps

**DS Port:** (Driver Station)
* For switch, laptop, etc.
* Speed: 10/100/1000 Mbps

# Port usage
After repetitive trial and error and talking with other teams and completely ignoring the official documentation, what we found works best is if we used both the aux ports and have DC 12v powering the radio that was more effective and heats the radio less.

We are using the aux ports because we can manually turn off the PoE

We dont want PoE because it heats the radio a lot and we dont use it at all

* Note: Keep the aux PoE _**OFF**_

![aux 1 and 2](https://frc-radio.vivid-hosting.net/~gitbook/image?url=https%3A%2F%2F4239402461-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FzaDthb1gXvbj84qIfOUE%252Fuploads%252FgOKoe4kvqPdtSL6hUNog%252Fimage.png%3Falt%3Dmedia%26token%3D11b95ae1-b3bd-4df0-a5d8-39cd52a5e7f8&width=768&dpr=1&quality=100&sign=1b316651&sv=2)

We are using just the dc power (12v connector) and the RoboRIO 2 plugged into the Aux 2 port.

This is because the RIO will try to send power to the radio and make it really hot, Note: power isnt consistent enough to use from just the RIO and why were using the DC input instead of the PoE

* _**USE 12v**_
* _**AUX 2 <- RIO**_

![front of radio](https://manuals.plus/wp-content/uploads/2024/03/Vivid-Hosting-VH-109-FRC-Radio-fig-4.png)

In the back of the radio, the DS port is the one that will be connecting to the PC running driverstation etc.

The Aux 1 port will be used to connect the PI.

* _**AUX 1 <- RaspberryPI**_
* _**DS <- PC**_

![back of radio](https://manuals.plus/wp-content/uploads/2024/03/Vivid-Hosting-VH-109-FRC-Radio-fig-3.png?ezimgfmt=rs:368x209/rscb1/ng:webp/ngcb1)

# Connecting to your PC
Use the **DS** (Driver Station) port to connect to your pc.

Can be used as a hard wire or to config the radio

# Radio config and management
The VH-109 device is also pre-programmed with a failsafe/management IP address in the 192.168.69.0/24 subnet to reach the management IP of the VH-109 radio.

Try:
* http://192.168.69.0/
* http://192.168.69.1/
* http://10.0.1.1/
* http://10.76.03.1/
* http://10.76.03.4/

Radios running firmware >1.1.0 (released 02/04/2024) include an mDNS responder. The radio can also be reached at http://radio.local/

![radio setup example](https://frc-radio.vivid-hosting.net/~gitbook/image?url=https%3A%2F%2F4239402461-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FzaDthb1gXvbj84qIfOUE%252Fuploads%252FXV3JYGusi9QaRiHww43l%252Fimage.png%3Falt%3Dmedia%26token%3Db8ccca59-b9f2-48f1-87a9-8c63757b887e&width=768&dpr=1&quality=100&sign=429eb26d&sv=2)

Use _**robot radio mode**_ when you only have one radio.

When DIP switch #3 is in the ON position **AND** a valid connection to an 6GHz 802.11ax Wi-Fi access point is **not present**, the radio will simultaneously broadcast as a 2.4GHz 802.11ax Wi-Fi access point with the SSID of "FRC-7603".

# My radio doesnt work as a robot radio but it worked last time i tried!!!!!!!!!

What I found works:
1. Shut off power to radio
2. Turn off 2.4/2.5 GHz mode (Switch labeled "3" at the bottom.) -> set to OFF
3. Power on radio with mode off
4. Wait until the radio lights stay consistent for a handful of seconds 
5. Switch on 2.4/2.5 GHz mode

It is most likely expecting itself to be in 5/6 GHz mode because it wants to connect to another radio set up as your PC's access point.

***
# Documentation:
* [WPILib Docs](https://docs.wpilib.org/en/stable/docs/zero-to-robot/step-3/radio-programming.html)
* [VH Quick Start Guide](https://frc-radio.vivid-hosting.net/overview/quick-start-guide)
* [VH Programming Your Radio At Home](https://frc-radio.vivid-hosting.net/overview/programming-your-radio-at-home)
* [VH Wiring Your Radio](https://frc-radio.vivid-hosting.net/overview/wiring-your-radio)
***
**Housing that im printing as the mount for the 2025 season**
https://cad.onshape.com/documents/1def8df335f32ce6183d33ff/w/ca76820e8058cb956912ce89/e/acf7540fc3cea0e02a8d2703?renderMode=0&uiState=663cdae17df36a0cab58ca48
* Note: Please make a little bigger to not be super tight with the radio
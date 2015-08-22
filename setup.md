# Setting Things Up

**NOTE:** The webpage probably knows more / goes into better detail than the numbers below. The numbered lists are simply summaries, but double check the above list (with the current year and not 2015) to make sure you are following every step.

## Setting Up Driver Laptop During Competition

1. Disable Wireless on computer
1. Start driver station
1. Charge computer
1. Go to matches to queue up on time (check schedule)
1. Wait until it’s your turn to go
1. Go to correct side / station number while other people are setting up heavy robot
1. Yell at them to turn on power if robot signal light is not blinking
1. Plug in Ethernet Cable
1. Make sure joysticks are plugged in
1. Make sure correct autonomous command is selected
1. Driver station should say FMS connected or something along those lines
1. Step behind the line
1. Wish your teammates good luck

## Setting Up Camera

http://wpilib.screenstepslive.com/s/4485/m/24194/l/288981-using-the-microsoft-lifecam-hd-3000

1. Plug Camera In
1. Add widget to smartdashboard
1. There’s also a program called FRC Dashboard that might work
1. Try using the dropdown menu to select the option that gives you an image

## Getting Software Set Up

#### Installing Java

http://wpilib.screenstepslive.com/s/4485/m/13503/l/145002-installing-eclipse-c-java

1. Download Eclipse
1. Install JDT and JDK if not already on computer
1. Configure eclipse (if you want - makes things easier)
1. Install plugins

#### Installing Driver Station, Other Utilities

http://wpilib.screenstepslive.com/s/4485/m/13503/l/144150-installing-the-frc-2015-update-suite-all-languages

1. Uninstall old stuff (optional)
1. Download Update (probably need to create an NI account)
1. Run download, enter serial number (probably in Kit of Parts?)

**SERIAL KEYS**
  - [[Serial|serial]]

#### Setting Up Driver Station

http://wpilib.screenstepslive.com/s/4485/m/13503/l/144976-frc-driver-station-software

1. Open Driver Station
1. Enter team number into settings
1. Rearrange joysticks in USB tab if necessary (if you click on a joystick and move the controller, stuff on the axes bars to the right should start moving)

## Setting Up Roborio

#### Configuring Roborio

http://wpilib.screenstepslive.com/s/4485/m/13503/l/273817-updating-your-roborio-firmware
1. Wire Roborio (connect to power)
1. Plug into computer using USB1 to USB2 cable
1. In your web browser, follow instructions on the link above

#### Imaging Roborio

http://wpilib.screenstepslive.com/s/4485/m/13503/l/144984-imaging-your-roborio

1. Roborio should still be plugged in, powered
1. Open Imaging Program
1. Enter in team number
1. Select correct image zip
1. Click “Reformat” button
**NOTE:** Make sure you disable firewalls / antivirus if you are having issues

#### Installing Java Onto Roborio

http://wpilib.screenstepslive.com/s/4485/m/13503/l/288822-installing-java-8-on-the-roborio-using-the-frc-roborio-java-installer-java-only

1. Roborio should still be plugged in, powered
1. Open Installer Program
1. Follow Instructions
1. Click on correct zip to download
1. Might need to create oracle account
1. Continue clicking buttons and doing what the link tells you

## Setting Up Bridge for Internal Testing

**NOTE:** This is different from competition

http://wpilib.screenstepslive.com/s/3120/m/8559/l/91405-programming-your-radio-for-home-use

1. Install JRE (Java Runtime Environment) if you have not
1. Disconnect all other ethernet cables, disconnect from wireless.
1. With ethernet cables, plug the cRIO into the bridge and the bridge into your computer.
1. Open up the FRC Bridge Configuration Utility

  ```
C:\Program Files\National Instruments\LabVIEW 2013\project\FRC Bridge Tool
  ```

  (It’s installed in the NI FRC Update)
1. Select LAN for the network interface
1. Follow instructions on the tool
1. Put in team number, password if desired, select DAP1522REVB, select operating mode (2.4 GHz).
1. Press configure
1. Open up your driver station, set your IP to 10.xx.yy.9 (10.28.54.9) with subnet mask of 255.0.0.0
1. Disconnect from any internet, connect to connection with team name (2854).
1. Woo hoo, you did it!

**Note:** This may be outdated - check screenstepslive for most up to date instructions

## Setting Up Wireless Bridge For Competition

Should be instructions, but:
1. Bring bridge to station up front (don’t need entire electrical board - they have power)
1. Plug the bridge in (power and ethernet), follow instructions on screen
1. Switch to correct mode, type in team number (don’t need to enter a passkey), press configure
1. You did it! You might want to make sure the bridge stays in this mode for the duration of the competition - if you want to use the bridge again later, you have to switch it back (see previous directions)

- Justin Lin

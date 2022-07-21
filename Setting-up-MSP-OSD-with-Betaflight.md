- Install DJI Assistant V2 for FPV
    - This will install the drivers so Windows knows how to interact with the devices when they are plugged in via USB. After running the installer, you don't need to actually run DJI Assistant unless you need to upgrade your firmware to the supported version.

- Plug in goggles to USB, power on
- Navigate to https://testing.fpv.wtf
	- Click Root, follow prompts.
- Run Margerine exploit:
    - 
- Navigate to https://testing.fpv.wtf
	- Run install wftos, follow prompts.
	- Install packages
		- MSP OSD

- Plug in air unit/lite to USB, power on
- Navigate to https://testing.fpv.wtf
	- Run install wftos
	- Install Packages
		- MSP OSD

- Plug FC into usb, check that OSD is configured in BF:
    - https://github.com/bri3d/msp-osd#flight-controller-setup
    - TLDR: 
        - Configure the following in BF CLI:
	        - set osd_displayport_device = MSP
	        - set displayport_msp_serial = <ConfiguratorUART - 1>
    - Set up your OSD in betaflight, just like you would do for analog.


- To confirm that everything is working:
    - Turn on goggles (without them being plugged in via USB)
    - Turn on air unit (as always, make sure it has a fan blowing over it while on the bench or it will eventually overheat.)
    - Once DJI OSD is running, press and hold goggles' Back button for 5 seconds (beyond when the display changes images.)
    - In a moment, the betaflight OSD should appear.


Repeat for all air units with which you want to use MSP-OSD.
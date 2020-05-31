- move all configuration variables which are unique to each setup (login/password, IP address, MAC address, temp probes addresses, pin numbers, etc) to a separate "config.h" file which can then be added to the .gitignore list in order to facilitate collaboration work on the main code

- when the Ethernet connection is lost the controller gets stuck trying to reconnect and restarts every 8 seconds (watchdog timer) whereas it should be running and doing its regulation job and try reconnect every now and then without restarting

- add default web server to configure the first connection to the LAN

- add touch screen to enable full control and calibration of the controller without having to use an MQTT client (autonomous)

- add RTC synchronization to a time-server when an intenret access is available

- implement a firmware-update-over-the-ethernet capability

- support for pool sanitation methods other than liquid Chlorine such as Bromine or salt

- dedicated PCB?

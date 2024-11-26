# MicaSense Altum-PT: Setup and Usage Guide
## Overview
The MicaSense Altum-PT is a multispectral sensor designed for aerial imaging applications. It supports Ethernet, PWM, and GPIO for triggering and connectivity. The device can capture images using different modes and integrates with a variety of power and connectivity options.


## Power Specifications
Voltage Range: 7.0 V DC (minimum) to 25.2 V DC (maximum).
Power Consumption:
12 W peak.
10 W continuous.
Power Sources:
Aircraft Battery: Shared with other onboard systems.
Rechargeable Lithium-Ion Battery: Independent source.


## Imager Bands and Outputs
The Altum-PT supports the following bands for data capture:

![image](https://github.com/user-attachments/assets/951b9df3-fa9f-4fdc-a9d4-4a154af03ae6)


## Wi-Fi Connect
1. Power On: Ensure the sensor is powered using the supplied or compatible power source.
1. Broadcasting: Once initialized, the sensor will broadcast a Wi-Fi signal.
SSID: Includes the sensor name and serial number (e.g., AltumPT-XXXXXX).
1. Password: The default password for the Wi-Fi access point is: micasense
1. Open a web browser and navigate to the sensor’s settings page by typing: http://192.168.10.254


## Data Handling and Outputs
Captured images and data are bundled into sets, often containing location metadata.

BMZ Files: These files include geospatial information and can be visualized using mapping tools like Google Maps.
Ensure each band is appropriately captured and analyzed based on project requirements.


[Altum-PT Integration Guide](https://support.micasense.com/hc/en-us/articles/4419868608407-Altum-PT-Integration-Guide)
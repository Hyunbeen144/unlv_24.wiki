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
![image](https://github.com/user-attachments/assets/10533064-cd8e-4b13-8097-ca7a927cf638)

## Data Handling and Outputs
Captured images and data are bundled into sets, often containing location metadata.

BMZ Files: These files include geospatial information and can be visualized using mapping tools like Google Maps.
Ensure each band is appropriately captured and analyzed based on project requirements.


[Altum-PT Integration Guide](https://support.micasense.com/hc/en-us/articles/4419868608407-Altum-PT-Integration-Guide)




# Image Processing Utilities
This repository provides several utilities for processing multispectral images captured with Altum cameras. Below are the details of each python script:

## 1. tif extract
Overview
The tif extract script visualizes basic .tif files and represents numerical values as colors.

Key Features
Provides a visual representation of .tif image data.
Demonstrates how numerical data in the file translates into color-coded images.
Examples
Example code is included in the repository to help users understand the basic functionality.

![image](https://github.com/user-attachments/assets/8cee6f8e-a7d8-4ab2-b863-08ee55dce9f6)

## 2. convert2rgb
Overview
The convert2rgb script reads three individual band images (e.g., red, green, and blue) from Altum PT image files and merges them into a single RGB image.

Features
Alignment (align version):
The aligned version of the script identifies feature points in each image and automatically aligns the three bands. This accounts for minor differences in the camera lens positions, ensuring that the output matches the accuracy of the main camera.
Results
Example output images for both standard and aligned versions are included for reference.
![RGB_image](https://github.com/user-attachments/assets/77cdddb5-9a3b-4bda-9691-ed33089b409b)


## 3. get_histogram
Overview
The get_histogram script processes .tif files to extract statistical information for both rows and columns in the image. It visualizes the image and plots statistical graphs.

Features
Statistics Visualization:
The script provides histograms for specified image coordinates based on input from argparse and sys.

### Output
* Heatmap Display: Visual representation of the image.
* Row-Wise Mean Plot: Average pixel values for each row.
* Column-Wise Mean Plot: Average pixel values for each column.
* Row Pixel Plot: Pixel values along the specified row.
* Column Pixel Plot: Pixel values along the specified column.
* If any of the provided indices exceed the image dimensions, an error message is displayed.

![Figure_1](https://github.com/user-attachments/assets/01819569-c4b8-40bf-85f2-d0f682c52f3a)


### sys.argv Version

`python get_histogram_sys.py <row> <column> <file_path>`

### argparse Version
`python get_histogram_argparse.py --row <row> --column <column> --file_path <file_path>`

row: Index of the row to visualize pixel values.
column: Index of the column to visualize pixel values.
file_path: Path to the image file to analyze.


## 4. Sources
Example images and a test script are provided for reference. The test .tif files are sourced from [Micasense](https://github.com/micasense/imageprocessing).
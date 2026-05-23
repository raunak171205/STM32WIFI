# STM32 IoT Wi-Fi JSON Server & Live Dashboard

### 👤 Student Information
* **Name:** RAUNAK
* **Roll Number / ID:** 2310994547
* **Course:** IoT Application Development (23EC362)
* **Institution:** Chitkara University

---

## 🎯 Experiment Objective
**Experiment-10:** To establish Wi-Fi connectivity and transmit sensor data to a remote server using HTTP requests.

## 🛠️ Apparatus & Tools
* **Hardware Platform:** STM32 Discovery Kit (B-L475E-IOT01A1)
* **Integrated Development Environment:** STM32CubeIDE
* **Serial Debugger Terminal:** Realterm

---

## 🚀 Architectural Overview
1. **STM32 Web Server:** The STM32 board links to a local Wi-Fi infrastructure network and acts as a local HTTP server listening on Port 80. It utilizes the onboard STLM20 temperature sensor to capture live micro-environment readings.
2. **REST Endpoints Exposed:**
   * `GET /data` -> Yields real-time JSON telemetry: `{"temperature": 25.34, "led": 0}`.
   * `POST /led` -> Receives parameter states (`led=1` or `led=0`) in the request payload body to dynamically switch the physical green LED2 state on the hardware.
   * `OPTIONS` -> Implements Cross-Origin Resource Sharing (CORS) preflight security responses to grant browsers smooth access.
3. **Web Client Application Dashboard:** An HTML5 single-page application that performs steady asymmetric polling requests every 500ms to visualize data and maintain a linear moving-average line chart tracking the last 30 data points.

---

## 🖥️ Setup and Execution Steps

### Step 1: Initialize the Project Base Template
1. Open **CubeMX** inside your STM32CubeIDE setup.
2. Click on **Access to Example Selector**.
3. Filter and select the **Wifi_HTTP_Server** example framework designed for the **B-L475E-IOT01A1** hardware platform and select install.
4. Copy or link the targeted `WiFi_HTTP_Server` project footprint directly into your designated development workspace.
5. Import it via `File > Open projects from file systems`.

### Step 2: Code Modification
* Update your source infrastructure configurations inside `Src/main.c` to bind to your local router environment:
  ```c
  #define SSID     "Your_WiFi_Name"
  #define PASSWORD "Your_WiFi_Password"

### Step 3: Deployment & IP Verification
1. Open the project project folder structure in **STM32CubeIDE**, compile the configuration stack, and flash the compiled binary image onto your **STM32 Discovery Board**.
2. Launch the **Realterm** serial communication terminal on your computer.
3. Access the port setup parameters and configure the environment settings to a `115200` baud rate profile.
4. Locate the available configuration list, toggle to select your active microcontroller hardware mapping link (e.g., `COM3`), and click **Change**.
5. Press the physical **Black Reset Button (RST)** on the STM32 board. The ongoing serial connection logs network infrastructure steps and prints out the dynamically assigned local IP address lease:
   ```text
   ****** STM32 WiFi JSON Server ******
   ES-WIFI Initialized.
   > MAC: 00:80:E1:B7:6E:94
   Connecting to 99999999...
   > WiFi Connected Successfully!
   > IP Address: 192.168.1.42
   ============================
   Server running at [http://192.168.1.42:80](http://192.168.1.42:80)
   ============================

This application shows how to make HTTP requests using the Es-WiFi module based 
on STM32Cube HAL. 

In this example, you will use Es_WiFi module and a web Browser to create a simple 
Web server. 

After opening a browser and navigating to es-WiFi shield's IP address, the 
B_L475E-IOT01ax board will be able to answer a HTTP request with es-WiFI shield. 

An HTTP client sends a request message to an HTTP server.
     
This application may be used with a Smartphone (more detailed setup
instructions are described in section "Hardware and Software environment").

If the USART is used to output a message on hyperterminal(#define TERMINAL_USE in 
main.c), log messages will be displayed on Hyperterminal to inform user about 
es_wifi module status 

The communication is done with a web browser application in a SmartPhone.

This HTTP server contains a html page:
  + LED control: allows to control the Green Led LED2 located in the 
    B_L475E-IOT01ax board
  + ADC conversion: it shows the temperature sensor converted value

@par Directory contents
 - WiFi/WiFi_HTTP_Server/Inc/main.h                   header for main.c module
 - WiFi/WiFi_HTTP_Server/Inc/stm32l4xx_hal_conf.h     HAL configuration file
 - WiFi/WiFi_HTTP_Server/Inc/stm32l4xx_it.h           STM32 interrupt handlers header file
 - WiFi/WiFi_HTTP_Server/Src/main.c                   Main Program
 - WiFi/WiFi_HTTP_Server/Src/system_stm32l4xx.c       STM32L4xx system clock configuration file
 - WiFi/WiFi_HTTP_Server/Src/stm32l4xx_it.c           STM32 interrupt handlers
 - WiFi/Common/Src/es_wifi.c                          Implementation of the ES_WIFI_XXX() API.
 - WiFi/Common/Src/es_wifi_io.c                       Implementation of the ES_WIFI_IO_XXX() API.
 - WiFi/Common/Src/wifi.c                             Implementation of the WIFI_XXX() API.
 - WiFi/Common/Inc/es_wifi.h                          Header for the functions and defines used by the es_wifi.c 
 - WiFi/Common/Inc/es_wifi_io.h                       Header for the functions and defines used by the es_wifi_io.c   
 - WiFi/Common/Inc/wifi.h                             Header for the functions and defines used by the wifi.c   

@par Hardware and Software environment

  - This application runs on STM32L475XX devices.
    
  - This application has been tested with the following environment:
     - B-L475E-IOT01A Rev-C board. 
 
 - Connect ST-Link cable to the PC USB port to display data on the HyperTerminal. 
    A virtual COM port will then appear in the HyperTerminal. 

  - Hyperterminal configuration:
    - Data Length = 7 Bits
    - One Stop Bit
    - Parity None
    - BaudRate = 115200 baud
    - Flow control: None 
	  
  - When using Android Phone
    - Configure your phone as Access Point
    - Update in main.c the following defines SSID and PASSWORD with your own AP settings
    - Open a Web browser
    - Put the es-wifi IP address displayed on the terminal in the web browser
    
In order to make the program work, you must do the following :
 - Open your preferred toolchain 
 - Rebuild all files and load your image into target memory
 - Check that DK board is connected to a remote PC before running the application
 - Run the application

 */

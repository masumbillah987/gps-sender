ESP32 GPS & HEADING RECEIVER FROM SMARTPHONE

  ------------------------------------------------------------
  PROJECT OVERVIEW
  ------------------------------------------------------------
  This project allows an ESP32 to receive real-time GPS
  coordinates (latitude, longitude) and compass heading from a
  smartphone browser using Wi-Fi.

  No GPS module or compass sensor is required. The smartphone
  provides all sensor data and sends it to the ESP32 via HTTP
  requests.
  ------------------------------------------------------------

FEATURES

-   Uses smartphone GPS (Latitude & Longitude)
-   Uses smartphone compass (Heading / Direction)
-   Real-time communication (0.5 second update)
-   ESP32 WebServer based
-   No cloud, no API keys
-   Works on Android and iPhone
-   Ideal for robotics and navigation projects

  ------------------------------------------------------------
  HOW THE SYSTEM WORKS
  ------------------------------------------------------------
  1. Smartphone browser reads GPS & compass sensors 2. Data is
  sent via HTTP GET request 3. ESP32 receives data through
  /gps endpoint 4. ESP32 processes or prints the values

  ------------------------------------------------------------

PROJECT FILES

1.  esp32_gps_receiver.ino -> ESP32 Arduino code
2.  index.html -> Smartphone browser code
3.  README / TEXT file -> Documentation

  ------------------------------------------------------------
  REQUIRED HARDWARE
  ------------------------------------------------------------
  - ESP32 board (any variant) - Smartphone (Android /
  iPhone) - Wi-Fi router or hotspot

  ------------------------------------------------------------

REQUIRED SOFTWARE

-   Arduino IDE
-   ESP32 board package installed
-   Mobile browser (Chrome / Safari)

  ------------------------------------------------------------
  ESP32 SETUP STEPS
  ------------------------------------------------------------
  STEP 1: Install ESP32 board support in Arduino IDE from
  Boards Manager.

  STEP 2: Open esp32_gps_receiver.ino

  STEP 3: Change Wi-Fi credentials:

  const char* ssid = “YOUR_WIFI_NAME”; const char* password =
  “YOUR_WIFI_PASSWORD”;

  STEP 4: Upload code to ESP32

  STEP 5: Open Serial Monitor (115200 baud) Note the ESP32 IP
  address displayed.
  ------------------------------------------------------------

HTML (PHONE) SETUP STEPS

STEP 1: Open index.html

STEP 2: Replace ESP32 IP address:

const ESP32_IP = “http://YOUR_ESP32_IP/gps”;

STEP 3: Open the file in a smartphone browser

STEP 4: Allow permissions: - Location - Motion / Compass

  ------------------------------------------------------------
  DATA FORMAT SENT TO ESP32
  ------------------------------------------------------------
  HTTP GET request example:

  /gps?lat=23.810332&lon=90.412518&heading=127.5

  ESP32 extracts: - Latitude - Longitude - Heading
  ------------------------------------------------------------

SERIAL MONITOR OUTPUT EXAMPLE

GPS DATA RECEIVED Latitude : 23.810332 Longitude : 90.412518 Heading :
127.5

  ------------------------------------------------------------
  IMPORTANT NOTES
  ------------------------------------------------------------
  - Phone and ESP32 must be on the same Wi-Fi network -
  Compass accuracy improves after calibration - Some browsers
  require HTTPS for sensor access - Do not reduce update
  interval below 500 ms

  ------------------------------------------------------------

POSSIBLE IMPROVEMENTS

-   Use JSON instead of GET parameters
-   WebSocket communication
-   HTTPS server
-   Autonomous navigation logic
-   Motor control using heading
-   Waypoint navigation

  ------------------------------------------------------------
  TROUBLESHOOTING
  ------------------------------------------------------------
  Problem: No data received Solution: - Check Wi-Fi
  connection - Verify ESP32 IP address - Allow browser
  permissions

  Problem: Heading always zero Solution: - Allow motion
  permission - Calibrate compass - Use
  deviceorientationabsolute event
  ------------------------------------------------------------

USE CASES

-   Autonomous robot navigation
-   GPS-based vehicle control
-   Direction-aware robotics
-   IoT tracking projects
-   Educational demonstrations

  ------------------------------------------------------------
  LICENSE
  ------------------------------------------------------------
  This project is open-source and free for personal and
  educational use.

  ------------------------------------------------------------

AUTHOR

Masum Billah | Embedded Systems | Robotics

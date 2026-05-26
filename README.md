# Weather Station

WiFi connected weather station on ESP8266

Reads indoor & outdoor temperature, humidity & air pressure

Displays data on LCD screen & live webpage

## Hardware
- ESP8266 Microcontroller
- BMP280
- DHT22
- 16x2 LCD
- Servo
- LEDs

## Pin References
- Pin 12: DHT22 data
- Pin 13: Servo signal
- Pin 2: Yellow LED
- Pin 14: Red LED
- Pin 15: Green LED
- SDA/SCL: BMP260 + LCD (I2C)

## Required Libraries
- ESP8266WebServer
- Adafruit BMP280
- Adafruit Unified Sensor
- DHT sensor library (by Adafruit)
- LiquidCrystal I2C
- Servo

## Setup
1. Clone or download this repository
2. In the sketch folder, create a file called secrets.h with your WiFi credentials:
   
       #define WIFI_SSID "your network name"
   
       #define WIFI_PASSWORD "your network password"
   
4. Open weather_station.ino in Arduino IDE
5. Select your ESP8266 board and port
6. Upload to the board

Once running, open the Serial Monitor at 9600 baud to find the device's IP address, then open that address in a browser to view the live dashboard.

## How it works
- Every 10 seconds the LCD switches between two pages of readings
- Every 55 seconds the servo updates to reflect current humidity
- Every 60 seconds the pressure trend is recalculated and the correspondling LED lights up:
    - Green: pressure rising (improving weather)
    - Yellow: pressure stable
    - Red: pressure falling (worsening weather)

## Notes
- secrets.h is listed in .gitignore and should never be committed
- The BMP280 is connected via I2C, if the sensor is not detected at startup, the sketch will halt and print an error to the Serial Monitor

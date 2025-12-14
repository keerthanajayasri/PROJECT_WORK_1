# REAL TIME aLCOHOL DETECTION AND INTELLIGENT VEHICLE TRACKING FRAMEWORK WITH IOT ENABLED DASHBOARD AND GSM ALERT MECHANISM
## INTRODUCTION :
The Real-Time Alcohol Detection System is designed to identify alcohol influence using a combination of sensor-based detection (MQ-3 Alcohol Sensor) and intelligent alerting mechanisms. The system continuously monitors the driver's breath using the alcohol sensor and immediately triggers alerts if the alcohol level crosses the permissible threshold. This solution aims to reduce drink-and-drive accidents by detecting intoxication early and notifying the responsible authorities or family members. The project also integrates a real-time IoT dashboard and GSM module to send SMS alerts, making the system suitable for smart vehicle safety applications.

## SCOPE OF THE PROJECT :
This project focuses on developing an embedded and IoT-enabled solution capable of:
- Monitoring alcohol levels in real time using a sensitive gas sensor.
- Alerting the user and authorities when alcohol levels exceed the threshold.
- Locking/controlling the vehicle ignition based on alcohol readings.
- Providing continuous data visualization through an IoT dashboard.
- Ensuring safety in personal vehicles, school buses, taxis, logistics fleets, and emergency vehicles.
The scope extends to both hardware integration (sensors, microcontroller, GSM module) and software implementation (Streamlit dashboard, database logs, real-time updates).

## FEATURES :
Real-Time Alcohol Detection using MQ-3 or equivalent sensor
Instant GSM Alerts to emergency contacts
Vehicle Ignition Control (optional) to prevent drunk driving
Live IoT Dashboard showing alcohol level trends
Buzzer/LED Alerts when threshold is breached
Compact embedded system suitable for all vehicles
## USAGES :
This system can be used in:
🚗 Personal Vehicles – Prevent drivers from operating vehicles under alcohol influence
🚌 School Buses – Ensures the driver isn't intoxicated before duty
🚕 Taxi / Ride Services – Safety measure for passengers
🚚 Logistics & Fleet Vehicles – Companies can monitor driver safety
🚑 Emergency Vehicles – Ensures responsible driving by staff
🏭 Industries – Workers operating heavy machinery can be monitored.
User-friendly web interface (optional Streamlit/Flask dashboard)
Low-cost and highly efficient safety mechanism

## SYSTEM ARCHITECTURE :
image
WORK FLOW :
1. Alcohol Detection
The MQ-3 alcohol sensor continuously monitors the surrounding air and measures the alcohol concentration level.

2. Signal Processing
The sensor output (analog voltage) is read by the microcontroller (Arduino/ESP32). The values are processed to determine if they cross the pre-set threshold.

3. Decision Making
If alcohol level > threshold:

Trigger buzzer + LED alert
Send data to IoT dashboard
Notify via GSM message
Disable vehicle ignition (optional)
4. Data Transmission
The microcontroller sends data to the cloud/IoT dashboard for real-time monitoring.

5. Dashboard Visualization
The Streamlit or cloud dashboard displays alcohol levels, system status, alerts, and logs.
## CODE 
```

keerthAnA jAyAsri <keerthanajayasri@gmail.com>
Thu 9 Oct, 10:24
to me

#include <LiquidCrystal_I2C.h>
#include <Wire.h>
#include <SoftwareSerial.h>
#include <TinyGPS++.h>

// Pin Definitions
int alcoholPin = A0;            // MQ-3 alcohol sensor connected to A0
int redLED = 8;                 // Red LED for alarm
int greenLED = 7;               // Green LED for normal condition
int engineRelay = 6;            // Relay for engine lock/unlock

// GPS setup
SoftwareSerial gpsSerial(4, 5);  // GPS module connected to pins 4 and 3
TinyGPSPlus gps;

// SIM800L setup
SoftwareSerial mySerial(2, 3);    // RX, TX for SIM800L (using SoftwareSerial)

// LCD Setup
LiquidCrystal_I2C lcd(0x27, 16, 2);  // LCD I2C address is 0x27 (default)

// Variables
float alcoholLevel = 0;
double latitude = 0.0;
double longitude = 0.0;

void setup() {
  // Initialize serial communication
  Serial.begin(9600);
  mySerial.begin(9600);
  gpsSerial.begin(9600);

  // Initialize LCD
  lcd.init();
  lcd.backlight();

  // Set pin modes
  pinMode(alcoholPin, INPUT);
  pinMode(redLED, OUTPUT);
  pinMode(greenLED, OUTPUT);
  pinMode(engineRelay, OUTPUT);

  // Initial welcome message
  lcd.print("   WELCOME TO");
  lcd.setCursor(0, 1);
  lcd.print("Smart Vehicle");
  delay(3000);
  lcd.clear();
  lcd.print(" Alcohol Detection ");
  lcd.setCursor(0, 1);
  lcd.print(" Engine Lock ");
  delay(3000);
  lcd.clear();
}

void loop() {
  // Read alcohol sensor value
  alcoholLevel = analogRead(alcoholPin);
  alcoholLevel = map(alcoholLevel, 0, 1023, 0, 1000);  // Mapping alcohol level to 0-1000

  // Get GPS data
  while (gpsSerial.available() > 0) {
    gps.encode(gpsSerial.read());
  }
  if (gps.location.isUpdated()) {
    latitude = gps.location.lat();
    longitude = gps.location.lng();
  }

  // Display alcohol level and GPS data on LCD
  lcd.clear();
  lcd.setCursor(0, 0);
  lcd.print("Alcohol Level:");
  lcd.setCursor(0, 1);
  lcd.print(alcoholLevel);

  // If alcohol level is high, trigger alarm and send SMS with location
  if (alcoholLevel > 480) {  // Set a threshold for alcohol detection
    digitalWrite(redLED, HIGH);  // Turn on red LED for alarm
    digitalWrite(greenLED, LOW); // Turn off green LED

    // Lock the engine
    digitalWrite(engineRelay, LOW); // Relay pin LOW for engine lock

    // Send SMS with location
    SendMessage();

    // Display on LCD
    lcd.clear();
    lcd.setCursor(0, 0);
    lcd.print("Alcohol Detected");
    lcd.setCursor(0, 1);
    lcd.print("SMS Sent!");

    delay(2000);  // Wait for 2 seconds before returning to normal state
  } else {
    // If alcohol level is normal, turn on green LED and unlock engine
    digitalWrite(redLED, LOW);   // Turn off red LED
    digitalWrite(greenLED, HIGH); // Turn on green LED
    digitalWrite(engineRelay, HIGH); // Unlock the engine

    // Display on LCD
    lcd.clear();
    lcd.setCursor(0, 0);
  lcd.print(" Engine Unlocked ");
  lcd.setCursor(0, 1);
  lcd.print("Safe drive");
  delay(2000);
  }
}

void SendMessage() {
  // Get GPS location data
  Serial.print("Latitude= ");
  Serial.print(latitude, 6);
  Serial.print(" Longitude= ");
  Serial.println(longitude, 6);

  // List of phone numbers to send the SMS to
  String phoneNumbers[] = {"+919342565093", "+918825733591", "+918072213985"}; // Add more numbers here

  // Loop through each phone number and send the SMS
  for (int i = 0; i < sizeof(phoneNumbers) / sizeof(phoneNumbers[0]); i++) {
    // Send SMS with alcohol detection and location link
    mySerial.println("AT+CMGF=1");  // Set SMS format to text
    delay(1000);
    
    // Send SMS to each number
    mySerial.print("AT+CMGS=\"");
    mySerial.print(phoneNumbers[i]);  // Phone number from the list
    mySerial.println("\"\r");
    delay(1000);

    // Send message with clickable Google Maps link
    mySerial.print("Hi team135, Alcohol Detected! engine is locked. ");
    mySerial.print("Location: ");
    mySerial.print("https://www.google.com/maps?q=");
    mySerial.print(latitude, 6);  // Latitude with 6 decimal places
    mySerial.print(",");
    mySerial.println(longitude, 6);  // Longitude with 6 decimal places
    
    delay(100);
    
    // Send the end of the SMS message
    mySerial.println((char)26);  // Ctrl+Z to send SMS
    delay(1000);  // Give some time before sending the next message
  
  }
```
## User Alerts
SMS alert to registered mobile numbers
Real-time dashboard popups
Audible buzzer warning inside vehicle
TECHONOLOGIES USED :
Hardware Technologies:
MQ-3 Alcohol Sensor
Arduino / ESP32 Microcontroller
GSM Module (SIM800/SIM900)
Buzzer and LED Indicators
Jumper wires, resistors
Power supply module
Software Technologies:
Arduino IDE (for microcontroller programming)
Serial communication (UART)
Embedded C for Arduino.

## OUTPUT :
The Real-Time Alcohol Detection System provides continuous monitoring of alcohol levels and displays the live readings through the IoT dashboard or serial interface. When the alcohol concentration remains within the safe range, the system indicates a normal status. If the alcohol level crosses the threshold, the system immediately triggers a buzzer and LED alert, sends an SMS notification to the registered mobile number through the GSM module, and optionally disables vehicle ignition for safety. The dashboard updates in real time, showing warning messages, status indicators, and a graph of alcohol level variations. All sensor readings and alert events are recorded in the system logs, enabling easy tracking and analysis of driver safety conditions.
![circuit png](https://github.com/user-attachments/assets/c5dbcc23-9618-412a-a520-198dbd611a16)


## RESULT :
The Real-Time Alcohol Detection System successfully detects alcohol concentration with high accuracy and responds instantly when unsafe levels are identified. The system reliably triggers audible and visual alerts, sends automated SMS notifications through the GSM module, and updates the IoT dashboard in real time. The microcontroller processes sensor data smoothly and ensures immediate action, such as warning the driver or preventing vehicle ignition if required. The dashboard displays clear readings, warning messages, and logs, proving the system’s effectiveness in monitoring and preventing alcohol-influenced driving. Overall, the project achieves its objective of enhancing vehicle safety by providing a fast, low-cost, and dependable alcohol detection solution.

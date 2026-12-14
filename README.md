# Arduino-Smoke-Detector
Arduino-based smoke detection project with IOT alert indication.

#include <WiFi.h>
#include "ThingSpeak.h"

// WiFi credentials
const char* ssid = "A13";
const char* password = "dhiva@123";
// ThingSpeak details
unsigned long channelID = 1293177;
const char* writeAPIKey = "";

// ESP32 pins
#define MQ2_PIN 34
#define BUZZER_PIN 25
#define LED_PIN 26

// Sensor threshold: calibrate after testing
int smokeThreshold = 400;

WiFiClient client;

unsigned long lastUpload = 0;
const unsigned long uploadInterval = 20000;

void setup() {

  Serial.begin(115200);

  pinMode(BUZZER_PIN, OUTPUT);
  pinMode(LED_PIN, OUTPUT);

  digitalWrite(BUZZER_PIN, LOW);
  digitalWrite(LED_PIN, LOW);

  // Connect WiFi
  WiFi.mode(WIFI_STA);
  WiFi.begin(ssid, password);

  Serial.print("Connecting to WiFi");

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("\nWiFi Connected!");

  // Initialize ThingSpeak
  ThingSpeak.begin(client);

  Serial.println("Smoke Detector Started");
}

void loop() {

  // Read MQ2 sensor
  int smokeValue = analogRead(MQ2_PIN);

  Serial.print("Smoke Value: ");
  Serial.println(smokeValue);

  // Check smoke threshold
  int alertStatus = 0;

  if (smokeValue > smokeThreshold) {

    alertStatus = 1;

    digitalWrite(BUZZER_PIN, HIGH);
    digitalWrite(LED_PIN, HIGH);

    Serial.println("WARNING: High sensor reading!");

  } 
  else {

    digitalWrite(BUZZER_PIN, LOW);
    digitalWrite(LED_PIN, LOW);

    Serial.println("Normal sensor reading");
  }

  // Reconnect WiFi if disconnected
  if (WiFi.status() != WL_CONNECTED) {
    WiFi.reconnect();
  }

  // Upload data every 20 seconds
  if (WiFi.status() == WL_CONNECTED &&
      millis() - lastUpload >= uploadInterval) {

    lastUpload = millis();

    ThingSpeak.setField(1, smokeValue);
    ThingSpeak.setField(2, alertStatus);

    int response = ThingSpeak.writeFields(
      channelID,
      writeAPIKey
    );

    if (response == 200) {
      Serial.println("ThingSpeak Update Successful!");
    } 
    else {
      Serial.print("ThingSpeak Error: ");
      Serial.println(response);
    }
  }

  delay(500);
}

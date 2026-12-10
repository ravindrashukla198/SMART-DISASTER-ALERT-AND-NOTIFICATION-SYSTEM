# SMART-DISASTER-ALERT-AND-NOTIFICATION-SYSTEM
/*

  Smart Disaster Alert and Notification System

  ESP32 IoT gateway firmware

 

  Hardware inputs:

    GPIO 27 <- counter "hazard confirmed" output (HIGH after 3 consecutive

               abnormal samples)

    GPIO 26 <- 74LS74 flip-flop Q output (HIGH while local alarm is latched)

    GPIO  2 -> onboard status LED

 

  The siren, relay, flip-flop and counter are controlled by the external

  digital-logic circuit. This firmware monitors their outputs and reports

  status over MQTT. It does not replace the hardware safety path.

 

  Libraries:

    - PubSubClient by Nick O'Leary

    - ESP32 Arduino core (WiFi and Preferences are included)

*/

 

#include <WiFi.h>

#include <PubSubClient.h>

#include <Preferences.h>

 

// ------------------------- USER CONFIGURATION -----------------------------

// Replace these values before uploading. They are used only if no values

// have already been saved in ESP32 Preferences (NVS).

static const char *DEFAULT_WIFI_SSID     = "YOUR_WIFI_NAME";

static const char *DEFAULT_WIFI_PASSWORD = "YOUR_WIFI_PASSWORD";

static const char *DEFAULT_MQTT_HOST     = "broker.hivemq.com";

static const uint16_t MQTT_PORT           = 1883;

static const char *DEFAULT_MQTT_TOPIC     = "disaster/cyclone/node1";

 

// ------------------------------ PIN SETUP ---------------------------------

static const uint8_t PIN_CONFIRMED  = 27;

static const uint8_t PIN_LATCH_Q    = 26;

static const uint8_t PIN_STATUS_LED = 2;

 

// ------------------------------ TIMING ------------------------------------

static const unsigned long SAMPLE_INTERVAL_MS = 1000;

static const unsigned long HEARTBEAT_INTERVAL_MS = 30000;

static const unsigned long WIFI_RETRY_INTERVAL_MS = 15000;

static const unsigned long MQTT_RETRY_INTERVAL_MS = 5000;

 

// ------------------------------ OBJECTS -----------------------------------

Preferences preferences;

WiFiClient wifiClient;

PubSubClient mqttClient(wifiClient);

 

String wifiSsid;

String wifiPassword;

String mqttHost;

String mqttTopic;

 

uint8_t historyByte = 0;

bool previousAlarmState = false;

bool pendingAlarmUpdate = true;

 

unsigned long lastSampleTime = 0;

unsigned long lastHeartbeatTime = 0;

unsigned long lastWiFiAttempt = 0;

unsigned long lastMqttAttempt = 0;

 

// Read configuration from non-volatile flash. Defaults are used on first boot.

void loadConfiguration() {

  preferences.begin("cycloneCfg", true);  // read-only namespace

  wifiSsid     = preferences.getString("ssid", DEFAULT_WIFI_SSID);

  wifiPassword = preferences.getString("password", DEFAULT_WIFI_PASSWORD);

  mqttHost     = preferences.getString("broker", DEFAULT_MQTT_HOST);

  mqttTopic    = preferences.getString("topic", DEFAULT_MQTT_TOPIC);

  preferences.end();

 

  // Prevent accidental empty topic or broker values.

  if (mqttHost.length() == 0) mqttHost = DEFAULT_MQTT_HOST;

  if (mqttTopic.length() == 0) mqttTopic = DEFAULT_MQTT_TOPIC;

}

 

// Start or retry Wi-Fi without blocking the main loop.

void maintainWiFi(unsigned long now) {

  if (WiFi.status() == WL_CONNECTED) return;

  if (now - lastWiFiAttempt < WIFI_RETRY_INTERVAL_MS &&

      lastWiFiAttempt != 0) return;

 

  lastWiFiAttempt = now;

  Serial.println("Connecting to Wi-Fi...");

  WiFi.disconnect();

  WiFi.begin(wifiSsid.c_str(), wifiPassword.c_str());

}

 

// Publish current alarm and recent input history as a retained JSON message.

bool publishStatus(bool alarmState) {

  if (!mqttClient.connected()) return false;

 

  char payload[128];

  snprintf(payload, sizeof(payload),

           "{\"alarm\":%d,\"confirmed\":%d,\"history\":%u,\"uptime_s\":%lu}",

           alarmState ? 1 : 0,

           digitalRead(PIN_CONFIRMED) == HIGH ? 1 : 0,

           static_cast<unsigned int>(historyByte),

           millis() / 1000UL);

 

  bool sent = mqttClient.publish(mqttTopic.c_str(), payload, true);

  if (sent) {

    Serial.print("MQTT published: ");

    Serial.println(payload);

  } else {

    Serial.println("MQTT publish failed.");

  }

  return sent;

}

 

// Connect to MQTT at a controlled retry interval. The retained Last Will

// marks the node offline if the broker detects an unexpected disconnect.

void maintainMQTT(unsigned long now) {

  if (mqttClient.connected() || WiFi.status() != WL_CONNECTED) return;

  if (now - lastMqttAttempt < MQTT_RETRY_INTERVAL_MS &&

      lastMqttAttempt != 0) return;

 

  lastMqttAttempt = now;

 

  String clientId = "cyclone-node-" +

                    String(static_cast<uint32_t>(ESP.getEfuseMac()), HEX);

  String statusTopic = mqttTopic + "/status";

 

  Serial.print("Connecting to MQTT broker ");

  Serial.println(mqttHost);

 

  bool connected = mqttClient.connect(

      clientId.c_str(),

      nullptr, nullptr,

      statusTopic.c_str(),

      1,       // QoS

      true,    // retained Last Will

      "offline"

  );

 

  if (connected) {

    mqttClient.publish(statusTopic.c_str(), "online", true);

    Serial.println("MQTT connected.");

    pendingAlarmUpdate = true;  // send current state after every reconnection

  } else {

    Serial.print("MQTT connection failed, state=");

    Serial.println(mqttClient.state());

  }

}

 

void setup() {

  Serial.begin(115200);

 

  pinMode(PIN_CONFIRMED, INPUT);

  pinMode(PIN_LATCH_Q, INPUT);

  pinMode(PIN_STATUS_LED, OUTPUT);

 

  digitalWrite(PIN_STATUS_LED, LOW);

 

  loadConfiguration();

 

  WiFi.mode(WIFI_STA);

  mqttClient.setServer(mqttHost.c_str(), MQTT_PORT);

  mqttClient.setKeepAlive(30);

  mqttClient.setSocketTimeout(5);

  mqttClient.setBufferSize(256);

 

  // Read the actual hardware state at startup; do not assume the alarm is off.

  previousAlarmState = (digitalRead(PIN_LATCH_Q) == HIGH);

  digitalWrite(PIN_STATUS_LED, previousAlarmState ? HIGH : LOW);

  pendingAlarmUpdate = true;

 

  Serial.println();

  Serial.println("Cyclone alert ESP32 gateway started.");

  Serial.print("MQTT topic: ");

  Serial.println(mqttTopic);

}

 

void loop() {

  unsigned long now = millis();

 

  maintainWiFi(now);

  maintainMQTT(now);

 

  if (mqttClient.connected()) {

    mqttClient.loop();

  }

 

  // Sample hardware outputs once per second and maintain an 8-sample history.

  if (now - lastSampleTime >= SAMPLE_INTERVAL_MS) {

    lastSampleTime = now;

 

    bool confirmed = (digitalRead(PIN_CONFIRMED) == HIGH);

    bool alarmState = (digitalRead(PIN_LATCH_Q) == HIGH);

 

    historyByte = static_cast<uint8_t>((historyByte << 1) |

                                      (confirmed ? 1U : 0U));

 

    digitalWrite(PIN_STATUS_LED, alarmState ? HIGH : LOW);

 

    if (alarmState != previousAlarmState) {

      previousAlarmState = alarmState;

      pendingAlarmUpdate = true;

      Serial.println(alarmState ? "ALARM LATCHED" : "ALARM RESET");

    }

  }

 

  // If Wi-Fi/MQTT was unavailable during a state change, send the latest

  // alarm state as soon as the connection returns.

  if (pendingAlarmUpdate && mqttClient.connected()) {

    if (publishStatus(previousAlarmState)) {

      pendingAlarmUpdate = false;

    }

  }

 

  // Periodic heartbeat lets the dashboard know the node is still active.

  if (mqttClient.connected() &&

      now - lastHeartbeatTime >= HEARTBEAT_INTERVAL_MS) {

    lastHeartbeatTime = now;

    publishStatus(previousAlarmState);

  }

}


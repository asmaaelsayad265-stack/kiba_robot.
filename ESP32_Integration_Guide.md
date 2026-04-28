# دليل توصيل ESP32 بالويب سايد - ESP32 to Web Integration Guide

## نظرة عامة - Overview

يوضح هذا الدليل كيفية تنفيذ نظام تحكم كامل في الروبوت Kiba مع واجهة ويب متميزة بالتصميم، API موحد، ونظام اتصال عبر IP لضمان تزامن البيانات بين الويب والموبايل.

This guide explains how to implement a complete Kiba robot control system with a premium web interface, unified API, and IP-based connection system ensuring synchronized real-time data between web and mobile applications.

## متطلبات التنفيذ الكاملة - Complete Implementation Requirements

### 1. 🎨 متطلبات التصميم والمظهر (Design & UX)
- **المظهر**: تصميم Dark Theme (ثيم مظلم) بتقنية عالية (High-Tech feel)
- **العناصر**: بطاقات (Cards) واضحة ومنظمة لكل قسم (تحكم، حساسات، كاميرا)
- **خاصية معلومات الفريق**: زر بارز بعنوان "فريق العمل والمشرفون"
  - عند الضغط، تظهر نافذة منبثقة (Modal) أو صفحة مخصصة
  - تعرض أسماء أعضاء الفريق، المشرفين، والأطباء/الأساتذة

### 2. ⚙️ متطلبات التوافق والـ IP (Compatibility & Synchronization)
- **حقل إدخال IP موحد**: حقل إدخال (Input Field) واضح على واجهة الويب لإدخال IP الروبوت/الخادم
- **نقطة الاتصال الموحدة**: الويب والموبايل يتصلان بنفس IP للبيانات والأوامر
- **التزامن**: عرض نفس القيم الحية (Real-Time Data) في نفس اللحظة على كلا الواجهتين

### 3. 💾 متطلبات البيانات والـ API
- **عرض البيانات الحية**: قيم حساسات الروبوت فوراً:
  - درجة الحرارة (°C)
  - مستوى الغاز (ppm)
  - المسافة (cm)
  - حالة مستشعر اللهب
- **API مشترك موحد**: واجهة برمجية بـ JSON
  - **GET Requests**: قراءة بيانات الحساسات الحية
  - **POST/PUT Requests**: إرسال أوامر التحكم (Movement & Arm Servos)

## البنية المعمارية - Architecture

```
┌─────────────────┐    WebSocket    ┌─────────────────┐    HTTP     ┌─────────────────┐
│   Web Dashboard │◄────────────────┤ Backend Server  │◄───────────┤   ESP32 Sensors  │
│   (Bootstrap)   │                 │   Node.js       │             │   (Commands &    │
│   Mobile App    │◄────────────────┤   Socket.io     │◄───────────┤    Sensors)      │
└─────────────────┘                 └─────────────────┘             └─────────────────┘
                                                                │
                                                                │    HTTP
                                                                ▼
                                                       ┌─────────────────┐
                                                       │   ESP32 Camera  │
                                                       │   (Video Stream)│
                                                       └─────────────────┘
```

## متطلبات ESP32 - ESP32 Requirements

### الأجهزة المطلوبة - Required Hardware
- **ESP32 الأول (الحساسات)**: ESP32-WROOM-32 مع حساسات
  - حساسات: درجة حرارة، غاز، لهب، مسافة
  - محركات الروبوت (4 محركات للذراع)
  - واي فاي
- **ESP32 الثاني (الكاميرا)**: ESP32-CAM مع كاميرا
  - كاميرا OV2640 أو OV7670
  - واي فاي

### المكتبات المطلوبة - Required Libraries
```cpp
#include <WiFi.h>
#include <WebServer.h>
#include <ArduinoJson.h>
#include <ESP32Servo.h>
```

## إعداد ESP32 - ESP32 Setup

### ESP32 الأول - Sensors & Commands (ESP32-WROOM-32)

#### 1. إعداد الشبكة - Network Setup
```cpp
const char* ssid = "Your_WiFi_Name";
const char* password = "Your_WiFi_Password";

WiFiServer server(80); // HTTP server on port 80
```

#### 2. نقاط النهاية للـ ESP32 الأول - Endpoints for ESP32 #1
- `POST /command` - استقبال أوامر التحكم
- `GET /sensors` - إرسال بيانات الحساسات

### ESP32 الثاني - Camera (ESP32-CAM)

#### 1. إعداد الشبكة - Network Setup
```cpp
const char* ssid = "Your_WiFi_Name";
const char* password = "Your_WiFi_Password";

WiFiServer server(80); // HTTP server on port 80
```

#### 2. نقاط النهاية للـ ESP32 الثاني - Endpoints for ESP32 #2
- `GET /camera` - إرسال إطار الكاميرا

### 2. تعريف المحركات - Servo Definitions
```cpp
#include <ESP32Servo.h>

Servo shoulderServo;
Servo elbowServo;
Servo wristServo;
Servo gripperServo;

#define SHOULDER_PIN 12
#define ELBOW_PIN 13
#define WRIST_PIN 14
#define GRIPPER_PIN 15
```

### 3. تعريف الحساسات - Sensor Definitions
```cpp
#define TEMP_SENSOR_PIN 34
#define GAS_SENSOR_PIN 35
#define FLAME_SENSOR_PIN 32
#define DISTANCE_TRIG_PIN 25
#define DISTANCE_ECHO_PIN 26

// متغيرات تخزين البيانات
float temperature = 0.0;
int gasLevel = 0;
bool flameDetected = false;
int distance = 0;
```

## نقاط النهاية المطلوبة - Required Endpoints

### POST /command - استقبال الأوامر
```cpp
void handleCommand() {
  if (server.method() == HTTP_POST) {
    String payload = server.arg("plain");
    DynamicJsonDocument doc(1024);
    deserializeJson(doc, payload);

    String command = doc["command"];

    // معالجة الأمر
    processCommand(command);

    // إرسال الرد
    DynamicJsonDocument response(1024);
    response["success"] = true;
    response["command"] = command;

    String responseStr;
    serializeJson(response, responseStr);
    server.send(200, "application/json", responseStr);
  }
}
```

### GET /sensors - إرسال بيانات الحساسات
```cpp
void handleSensors() {
  // قراءة الحساسات
  readSensors();

  // إنشاء الرد JSON
  DynamicJsonDocument response(1024);
  response["temperature"] = temperature;
  response["gas"] = gasLevel;
  response["flame"] = flameDetected ? 1 : 0;
  response["distance"] = distance;

  String responseStr;
  serializeJson(response, responseStr);
  server.send(200, "application/json", responseStr);
}
```

### GET /camera - إرسال إطار الكاميرا (اختياري)
```cpp
void handleCamera() {
  // التقاط صورة من الكاميرا
  camera_fb_t * fb = esp_camera_fb_get();

  if (!fb) {
    server.send(500, "text/plain", "Camera capture failed");
    return;
  }

  // إرسال البيانات الثنائية
  server.send_P(200, "image/jpeg", (const char *)fb->buf, fb->len);

  // تحرير الذاكرة
  esp_camera_fb_return(fb);
}
```

## معالجة الأوامر - Command Processing

### دالة معالجة الأوامر - Command Processing Function
```cpp
void processCommand(String command) {
  if (command == "move:up") {
    moveForward();
  } else if (command == "move:down") {
    moveBackward();
  } else if (command == "move:left") {
    moveLeft();
  } else if (command == "move:right") {
    moveRight();
  } else if (command == "shoulder:forward") {
    shoulderServo.write(shoulderServo.read() + 10);
  } else if (command == "shoulder:backward") {
    shoulderServo.write(shoulderServo.read() - 10);
  } else if (command == "elbow:forward") {
    elbowServo.write(elbowServo.read() + 10);
  } else if (command == "elbow:backward") {
    elbowServo.write(elbowServo.read() - 10);
  } else if (command == "wrist:forward") {
    wristServo.write(wristServo.read() + 10);
  } else if (command == "wrist:backward") {
    wristServo.write(wristServo.read() - 10);
  } else if (command == "gripper:forward") {
    gripperServo.write(gripperServo.read() + 10);
  } else if (command == "gripper:backward") {
    gripperServo.write(gripperServo.read() - 10);
  } else if (command == "emergency:stop") {
    emergencyStop();
  }
}
```

## قراءة الحساسات - Sensor Reading

### دالة قراءة الحساسات - Sensor Reading Function
```cpp
void readSensors() {
  // قراءة درجة الحرارة
  int tempRaw = analogRead(TEMP_SENSOR_PIN);
  temperature = (tempRaw / 4095.0) * 100.0; // تحويل لدرجة حرارة

  // قراءة مستوى الغاز
  gasLevel = analogRead(GAS_SENSOR_PIN);

  // قراءة كاشف اللهب
  flameDetected = digitalRead(FLAME_SENSOR_PIN) == LOW;

  // قراءة المسافة
  digitalWrite(DISTANCE_TRIG_PIN, LOW);
  delayMicroseconds(2);
  digitalWrite(DISTANCE_TRIG_PIN, HIGH);
  delayMicroseconds(10);
  digitalWrite(DISTANCE_TRIG_PIN, LOW);

  long duration = pulseIn(DISTANCE_ECHO_PIN, HIGH);
  distance = duration * 0.034 / 2; // تحويل لسنتيمتر
}
```

## إعداد الخادم - Server Setup

### دالة إعداد الخادم - Server Setup Function
```cpp
void setupServer() {
  // تعريف نقاط النهاية
  server.on("/command", HTTP_POST, handleCommand);
  server.on("/sensors", HTTP_GET, handleSensors);
  server.on("/camera", HTTP_GET, handleCamera);

  // بدء الخادم
  server.begin();
  Serial.println("HTTP server started");
}
```

## دالة Setup الكاملة - Complete Setup Function
```cpp
void setup() {
  Serial.begin(115200);

  // إعداد الشبكة
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) {
    delay(1000);
    Serial.println("Connecting to WiFi...");
  }
  Serial.println("Connected to WiFi");
  Serial.print("IP Address: ");
  Serial.println(WiFi.localIP());

  // إعداد المحركات
  shoulderServo.attach(SHOULDER_PIN);
  elbowServo.attach(ELBOW_PIN);
  wristServo.attach(WRIST_PIN);
  gripperServo.attach(GRIPPER_PIN);

  // إعداد الحساسات
  pinMode(FLAME_SENSOR_PIN, INPUT);
  pinMode(DISTANCE_TRIG_PIN, OUTPUT);
  pinMode(DISTANCE_ECHO_PIN, INPUT);

  // إعداد الكاميرا (إذا كانت متوفرة)
  setupCamera();

  // إعداد الخادم
  setupServer();
}
```

## دالة Loop - Main Loop
```cpp
void loop() {
  server.handleClient();

  // قراءة الحساسات بشكل دوري
  static unsigned long lastSensorRead = 0;
  if (millis() - lastSensorRead > 1000) { // كل ثانية
    readSensors();
    lastSensorRead = millis();
  }
}
```

## إعداد الخادم الخلفي - Backend Server Configuration

### ملف .env - Environment File
```env
# ESP32 Configuration
ESP32_SENSOR_IP=192.168.1.50    # IP الخاص بـ ESP32 الحساسات
ESP32_CAMERA_IP=192.168.1.51    # IP الخاص بـ ESP32 الكاميرا

# Connection Settings
ESP32_CONNECTION_TIMEOUT=5000
SENSOR_UPDATE_INTERVAL=1000
CAMERA_UPDATE_INTERVAL=100

# Web Dashboard Settings
WEB_PORT=3000
WEBSOCKET_ENABLED=true
```

### API Endpoints المطلوبة - Required API Endpoints

#### GET /api/sensors - قراءة بيانات الحساسات
```json
{
  "temperature": 25.5,
  "gas": 450,
  "flame": 0,
  "distance": 120,
  "timestamp": "2024-01-01T12:00:00Z"
}
```

#### POST /api/command - إرسال أوامر التحكم
```json
{
  "command": "move:up",
  "parameters": {}
}
```

#### GET /api/camera - الحصول على إطار الكاميرا
```json
{
  "image": "base64_encoded_image",
  "timestamp": "2024-01-01T12:00:00Z"
}
```

### WebSocket Events - أحداث WebSocket للبيانات الحية
- `sensor-update`: إرسال بيانات الحساسات كل ثانية
- `camera-update`: إرسال إطارات الكاميرا كل 100ms
- `command-response`: رد على الأوامر المرسلة

## اختبار النظام - System Testing

### 1. اختبار الاتصال - Connection Test
```bash
# اختبار نقطة نهاية الحساسات
curl http://192.168.1.50/sensors

# اختبار إرسال أمر
curl -X POST http://192.168.1.50/command \
  -H "Content-Type: application/json" \
  -d '{"command": "move:up"}'
```

### 2. اختبار الخادم الخلفي - Backend Test
```bash
# تشغيل الخادم
cd kiba_backend
npm start

# اختبار الخادم
curl http://localhost:3000/api/status
curl http://localhost:3000/api/sensors
curl -X POST http://localhost:3000/api/command \
  -H "Content-Type: application/json" \
  -d '{"command": "move:up"}'
```

### 3. اختبار الواجهة الأمامية - Frontend Test
```bash
# فتح الداشبورد
# ../kiba_web_dashboard_bootstrap/index.html
```

### 4. اختبار التزامن - Synchronization Test
- افتح الويب داشبورد في متصفحين مختلفين
- افتح التطبيق الموبايل
- تأكد من أن جميع الواجهات تعرض نفس البيانات الحية في نفس الوقت
- اختبر إرسال أوامر من واجهة واحدة وتأكد من الاستجابة على جميع الواجهات

### 5. اختبار التصميم - Design Test
- تأكد من أن الثيم المظلم يعمل بشكل صحيح
- اختبر زر "فريق العمل والمشرفون" وتأكد من ظهور النافذة المنبثقة
- اختبر حقل إدخال IP وتأكد من حفظ الإعدادات

## استكشاف الأخطاء - Troubleshooting

### مشاكل شائعة - Common Issues

1. **ESP32 لا يتصل بالشبكة**
   - تحقق من اسم الشبكة وكلمة المرور
   - تأكد من تغطية الشبكة في موقع ESP32

2. **الخادم الخلفي لا يستقبل البيانات**
   - تحقق من IP الخاص بـ ESP32 في ملف .env
   - تأكد من أن ESP32 يعمل على المنفذ 80

3. **الأوامر لا تعمل**
   - تحقق من console.log في ESP32
   - تأكد من توصيل المحركات بشكل صحيح

4. **بيانات الحساسات غير صحيحة**
   - تحقق من توصيل الحساسات
   - تأكد من قراءة القيم الصحيحة

## الأمان - Security

### نصائح أمنية - Security Tips
- استخدم شبكة محلية آمنة
- لا تعرض ESP32 على الإنترنت المباشر
- استخدم كلمات مرور قوية للواي فاي
- حدث البرمجيات بانتظام

## الخطوات التالية - Next Steps

1. **تنفيذ الكود على ESP32**
2. **اختبار جميع نقاط النهاية**
3. **توصيل الخادم الخلفي**
4. **اختبار الواجهة الأمامية**
5. **إضافة المزيد من الميزات**

## المساعدة - Help

إذا واجهت أي مشاكل:
1. تحقق من السجلات (logs) في ESP32
2. تحقق من console في المتصفح
3. راجع ملف README.md للخادم الخلفي
4. تحقق من الاتصال الشبكي

---

هذا الدليل يوفر أساس متكامل لتوصيل ESP32 بالنظام. تأكد من اتباع الخطوات بالترتيب واختبار كل جزء قبل الانتقال للجزء التالي.

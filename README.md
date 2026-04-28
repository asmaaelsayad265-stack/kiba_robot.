# Kiba Robot Mobile App

A Flutter application for controlling and monitoring the Kiba Robot with real-time sensor data, alerts, and remote control capabilities.

## 👥 Team Members

### Project Team
1. حسن مصطفى محمد إبراهيم
2. حسين محمد أحمد محمد
3. عبد الوهاب شحات علي عبد الله
4. وليد محمد فهمي فراج
5. إيمان موسى محمود أحمد
6. أسماء سالم أحمد سيد
7. أمل سامي كمال محمد
8. أمنية محمد إبراهيم أحمد
9. آلاء إبراهيم حسين المراكبي
10. آية أحمد علي أحمد
11. بثينة عبد المجيد علم الدين عبد الرحيم
12. تسابيح حسام الدين حلمي علي
13. حبيبة إبراهيم الدسوقي عبد الله
14. داليا مجدي مصطفى إبراهيم
15. رحاب إبراهيم محمود أحمد
16. رقية أحمد علي خليل
17. زينب محمد عبد العال الضوي
18. سماح محروس شوقي أحمد
19. سهيلة هشام محمد عبد الفتاح
20. شهد أحمد عباس أحمد
21. شهد أيمن محمد محمد
22. شهد ناصر فراج محمد
23. علياء وائل عبد الحليم عبد الحي
24. غادة ثروت حنفي أحمد
25. فاطمة كمال سعد حماد
26. مادونا ميخائيل جاد ذكي
27. منار النمر سيف النصر عز الدين
28. نسمة عبد الله حسين حامد
29. نورهان محسن محمد شيبه الحمد
30. هبه أيمن محمد أبو دهب

### 👩‍🏫 Supervision Committee

**Assistant Lecturer:** رشا سيد قاسم

**Supervision Committee:**
- Professor Dr. أحمد محمد سيد منتصر
- Dr. هبه حسين أحمد

## Features

- **Dashboard**: Real-time display of sensor data (Gas, Smoke, Flame) with visual indicators
- **Control Panel**: Remote control for robot movement and arm operations
- **Alerts System**: Local notifications for threshold breaches with history logging
- **Settings**: Configure ESP IP, thresholds, mock mode, and theme preferences
- **Debug Screen**: View API responses and current data for testing

## Setup Instructions

### Prerequisites
- Flutter SDK >= 3.9.0
- Android Studio or VS Code with Flutter extensions
- Android device or emulator (API 21+)

### Installation
1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd kiba_robot
   ```

2. Install dependencies:
   ```bash
   flutter pub get
   ```

3. Generate Hive adapters:
   ```bash
   flutter pub run build_runner build
   ```

4. Run the app:
   ```bash
   flutter run
   ```

## Configuration

### ESP Setup
1. Go to Settings screen in the app
2. Enter your ESP's IP address (e.g., `192.168.1.50`)
3. Toggle off "Mock Mode" to connect to real hardware
4. Test connection using the "Test Connection" button

### Thresholds
- Gas Threshold: Default 500.0
- Smoke Threshold: Default 300.0
- Adjust in Settings to match your sensor requirements

## API Endpoints

The app expects the ESP to provide these endpoints:

### GET /sensor
Returns JSON with sensor data:
```json
{
  "gas": 450.5,
  "smoke": 250.3,
  "flame": 0
}
```

### POST /command
Accepts JSON commands:
```json
{
  "cmd": "move:left"
}
```

Supported commands:
- `move:left`, `move:right`, `move:up`, `move:down`
- `arm:open`, `arm:close`
- `emergency:stop`

## Mock Mode

When ESP is not available or Mock Mode is enabled:
- Generates random sensor data every 2 seconds
- Simulates command responses
- Perfect for testing UI and functionality without hardware

## Permissions

The app requires:
- Internet access for ESP communication
- Network state access
- Notification permissions for alerts

## Architecture

- **State Management**: Riverpod for reactive state management
- **Local Storage**: Hive for settings and alert history
- **Networking**: HTTP package for ESP communication
- **Notifications**: Flutter Local Notifications for alerts

## Troubleshooting

### Build Issues
- Ensure Flutter SDK version matches `pubspec.yaml`
- Run `flutter clean` and `flutter pub get`
- Check Android SDK versions in `android/app/build.gradle.kts`

### Connection Issues
- Verify ESP IP address in Settings
- Check network connectivity
- Use Debug screen to view API responses
- Switch to Mock Mode for testing

### Notifications Not Working
- Grant notification permissions in Android settings
- Check that the app has POST_NOTIFICATIONS permission

## Development

### Adding New Features
1. Create models in `lib/models/`
2. Add providers in `lib/providers/`
3. Create UI screens in `lib/screens/`
4. Update routes in `lib/main.dart`

### Testing
- Use Mock Mode for UI testing
- Debug screen shows real-time data
- Check console logs for API errors

## License

This project is licensed under the MIT License.

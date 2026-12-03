# Calculator+ (com.privacy.vaulthider)

פרויקט Android Studio מלא להסתרת אפליקציות.

## איך לקמפל לקובץ APK
1. חלץ את קובץ ה-ZIP לתיקייה במחשב.
2. פתח את **Android Studio** ובחר `Open` על התיקייה שחילצת.
3. המתן לסיום ה-Gradle Sync.
4. בתפריט העליון: `Build > Build Bundle(s) / APK(s) > Build APK(s)`.
5. קובץ ה-APK יווצר בנתיב:
   `app/build/outputs/apk/debug/app-debug.apk`

## פתיחת הכספת
- פתח את האפליקציה (**Calculator+**).
- הקלד במחשבון את הקוד הסודי `1234` ולחץ `=`.

## הפעלת הסתרה מלאה ברמת מערכת ההפעלה (Device Owner - ללא Root)
חבר את הטלפון למחשב עם USB Debugging והרץ:
```bash
adb shell dpm set-device-owner com.privacy.vaulthider/.VaultDeviceAdminReceiver
```
(שים לב: יש להסיר זמנית חשבונות Google מהמכשיר לפני הרצת הפקודה, ולאחר ההפעלה ניתן להוסיף אותם בחזרה).


# React Native — Publishing to Apple App Store


## 🔧 สิ่งที่ต้องเตรียมก่อนเริ่ม

- Mac ที่ติดตั้ง **Xcode**
- บัญชี **Apple Developer** (แบบชำระเงิน)

---

## 1. Configure Release Scheme (ตั้งค่าสำหรับ Build เวอร์ชันจริง)

แอปที่เผยแพร่ต้องใช้โหมด **Release** ไม่ใช่โหมด Debug

1. เปิด Xcode แล้วเลือกเมนู  
   **Product → Scheme → Edit Scheme**
2. ที่แท็บ **Run**, เปลี่ยน  
   **Build Configuration** เป็น `Release`

---

## 2. Build App สำหรับ Release

หลังตั้งค่า Release แล้ว:

1. เปิดโฟลเดอร์ `ios/` ของโปรเจกต์  
   ```bash
   cd ios
   open .
เปิดไฟล์ YOUR_APP_NAME.xcworkspace

2. ที่ Xcode เลือกเมนู
Product → Build (หรือกด Cmd + B)

ผลจะเป็น Build เวอร์ชัน Release พร้อมให้ทดสอบและส่งต่อ

## 3. Archive App

เมื่อพร้อมจะส่งจริง:

1. ที่ Xcode เลือก
Product → Archive

ตั้งค่าตัวเลือก:

2. ให้เลือกอุปกรณ์แบบ Any iOS Device (arm64)

ตรวจสอบ Bundle Identifier ต้องตรงกับที่ตั้งใน Apple Developer 
React Native

## 4. Distribute App

หลัง Build และ Archive แล้ว จะมีหน้าต่าง Archive ปรากฏขึ้น:

1. คลิก Distribute App

2. เลือก App Store Connect

3. เลือก Upload

4. เลือก:

Automatically Manage Signing หรือ

Manually Manage Signing

5. คลิก Upload

เมื่ออัปโหลดเสร็จแล้ว Build จะโผล่ใน App Store Connect → TestFlight


# React Native — การสร้าง Signed APK/Android App Bundle
---

## 1. ทำความเข้าใจก่อน

Android ต้องการให้แอป **ถูกเซ็นลายเซ็นดิจิทัล** ก่อนที่สามารถติดตั้งได้ หรือเผยแพร่บน Play Store โดยจะต้องใช้:

- **upload key** เพื่อเซ็นไฟล์แอปก่อนส่งให้ Google  
- หลังส่งขึ้น Play Store แล้ว Google จะจัดการ App Signing ให้  
(ถ้ายังไม่ได้เปิด App Signing by Google Play)

---

## 2. สร้าง Keystore (upload key)

ใช้คำสั่ง `keytool` เพื่อสร้างไฟล์ keystore สำหรับเซ็นแอป

**Windows/macOS/Linux**

```bash
keytool -genkeypair -v -storetype PKCS12 \
  -keystore my-upload-key.keystore \
  -alias my-key-alias \
  -keyalg RSA -keysize 2048 -validity 10000
```

📌 จำรหัสผ่าน store password, key password, และ alias เอาไว้ให้ดี
อย่าเก็บไฟล์ keystore ในที่สาธารณะหรือใน GitHub!
## 3. ตั้งค่าตัวแปร Gradle

วางไฟล์ my-upload-key.keystore ไว้ในโฟลเดอร์:

android/app


จากนั้นแก้ไฟล์ ~/.gradle/gradle.properties หรือ android/gradle.properties ดังนี้:
```
MYAPP_UPLOAD_STORE_FILE=my-upload-key.keystore
MYAPP_UPLOAD_KEY_ALIAS=my-key-alias
MYAPP_UPLOAD_STORE_PASSWORD=รหัสผ่านของ keystore
MYAPP_UPLOAD_KEY_PASSWORD=รหัสผ่านของ key
```

✔️ ตัวแปรนี้จะถูกใช้ในขั้นตอนเซ็นลายเซ็นต่อไป 
React Native

## 4. อัปเดต Gradle Config ให้รองรับ Signing

แก้ไฟล์:

android/app/build.gradle


เพิ่มโค้ดเซ็ต signingConfigs:
```
android {
    ...

    signingConfigs {
        release {
            if (project.hasProperty('MYAPP_UPLOAD_STORE_FILE')) {
                storeFile file(MYAPP_UPLOAD_STORE_FILE)
                storePassword MYAPP_UPLOAD_STORE_PASSWORD
                keyAlias MYAPP_UPLOAD_KEY_ALIAS
                keyPassword MYAPP_UPLOAD_KEY_PASSWORD
            }
        }
    }

    buildTypes {
        release {
            signingConfig signingConfigs.release
        }
    }
}
```

📌 ขั้นตอนนี้ทำให้ Gradle ใช้ signing key ในการสร้างไฟล์ release build 
React Native

## 5. สร้างไฟล์ Release AAB หรือ APK

เปิด Terminal แล้วรัน:
```
cd android
./gradlew bundleRelease
```

ไฟล์จะถูกสร้างที่:

android/app/build/outputs/bundle/release/app-release.aab


✔️ นำไฟล์นี้ไปอัปโหลดที่ Google Play Console

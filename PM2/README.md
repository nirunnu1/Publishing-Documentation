# PM2.5
## WEB

### 1. ตรวจสอบ liffId

```js
//un pm25activity
//const liffId = "2007139310-z72ANxNN";
//CMU pm25activity
//const liffId = "2007142861-Mjmg684E";

//un pm25register
//const liffId1 = "2007139310-3jrL9V99";
//CMU pm25register
// const liffId1 = "2007142861-j9Mvbxer";
```

### 2. วิธีสั่ง Build

เปิด Terminal / Command Prompt ในโฟลเดอร์โปรเจกต์ แล้วพิมพ์
```bash
npm run build
```

หรือ (ถ้าใช้ yarn)
```bash
yarn build
```

### 3. ผลลัพธ์หลัง Build เสร็จ

จะได้โฟลเดอร์ใหม่ชื่อ build/

โครงสร้าง:
```
build/
 ├─ index.html
 ├─ static/
 │   ├─ js/
 │   ├─ css/
 │   └─ media/
```

📌 ไฟล์ในโฟลเดอร์นี้คือไฟล์ที่เอาไปใช้งานจริง (Deploy)

## API

### 1. ตรวจสอบ liffId

```js
//un
//const liffID = "2007139310-z72ANxNN";
//CMU
// const liffID = "2007142861-Mjmg684E";
```
โครงสร้าง:
```
api/
```
ไฟล์ในโฟลเดอร์นี้คือไฟล์ที่เอาไปใช้งานจริง (Deploy)
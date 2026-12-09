# 🚗 Automotive ADAS Prototype on FreeRTOS (ESP32)

โครงงานจำลองระบบช่วยเหลือผู้ขับขี่ขั้นสูง (**ADAS - Advanced Driver-Assistance Systems**) บนระบบปฏิบัติการเวลาจริง (**FreeRTOS**) โดยใช้ไมโครคอนโทรลเลอร์ **ESP32** เป็นหน่วยประมวลผลหลัก เพื่อสาธิตการทำงานแบบ Multi-tasking, การจัดลำดับความสำคัญของงาน (Priority Preemption) และการจัดการทรัพยากรร่วมกันแบบ Real-Time

---

## 📋 สารบัญ (Table of Contents)
- [ภาพรวมระบบ (Overview)](#-ภาพรวมระบบ-overview)
- [ฟีเจอร์หลัก (Key Features)](#-ฟีเจอร์หลัก-key-features)
- [สถาปัตยกรรมระบบและ RTOS (System & RTOS Architecture)](#-สถาปัตยกรรมระบบและ-rtos-system--rtos-architecture)
- [อุปกรณ์ฮาร์ดแวร์ (Hardware Components)](#-อุปกรณ์ฮาร์ดแวร์-hardware-components)
- [ตารางการต่อขา (Pinout Configuration)](#-ตารางการต่อขา-pinout-configuration)
- [ขั้นตอนการทดลองและสาธิต (Demo & Testing Scenarios)](#-ขั้นตอนการทดลองและสาธิต-demo--testing-scenarios)

---

## 🎯 ภาพรวมระบบ (Overview)

ในระบบอิเล็กทรอนิกส์ยานยนต์สมัยใหม่ การประมวลผลข้อมูลจากเซนเซอร์หลายตัวพร้อมกันจำเป็นต้องอาศัย **RTOS (Real-Time Operating System)** เพื่อให้มั่นใจว่าระบบความปลอดภัยวิกฤต (เช่น ระบบเบรกฉุกเฉิน) สามารถทำงานได้ทันเวลาโดยไม่ถูกขัดจังหวะจากงานแสดงผลหน้าจอ

โปรเจคนี้จำลองการทำงานของกล่องควบคุม ADAS บนชุดทดสอบขนาดกะทัดรัด (Benchtop Prototype) โดยใช้การจำลองความเร็วรถเชิงซอฟต์แวร์ (`Task_VehiclePhysics`) ร่วมกับเซนเซอร์จริง และสามารถเปิด-ปิดการทำงานของแต่ละระบบย่อยได้อิสระผ่านสวิตช์

---

## ✨ ฟีเจอร์หลัก (Key Features)

1. **ACC (Adaptive Cruise Control) — ระบบควบคุมความเร็วอัตโนมัติแบบแปรผัน**
   * ตั้งค่าความเร็วเป้าหมายผ่าน Potentiometer (0 – 120 km/h)
   * **Speed Mode:** รักษาความเร็วตามค่าที่ตั้งไว้เมื่อทางโล่ง (> 40 cm)
   * **Follow Mode:** ชะลอความเร็วอัตโนมัติตามระยะห่างของวัตถุด้านหน้า (20 – 40 cm)

2. **FCM (Forward Collision Mitigation) — ระบบเตือนและลดความรุนแรงจากการชนด้านหน้า**
   * **Stage 1 (Warning):** ส่งเสียงเตือนผ่าน Buzzer และแสดงข้อความเตือนบนจอ OLED เมื่อเข้าใกล้ระยะอันตราย (10 – 20 cm)
   * **Stage 2 (Autonomous Emergency Braking):** แทรกคิวการทำงาน (Preempt) เพื่อตัดความเร็วจำลองเหลือ `0 km/h` ทันทีเมื่อเกิดการตัดหน้ากะทันหัน (< 10 cm)

3. **BSM & LCDN (Blind Spot Monitoring & Lane Change Notification) — ระบบเตือนจุดอับสายตาและขณะเปลี่ยนเลน**
   * **BSM:** เปิดไฟ LED สีส้มเตือนค้างไว้เมื่อตรวจพบวัตถุในมุมอับสายตาด้านข้าง
   * **LCDN:** กะพริบไฟ LED ถี่พร้อมส่งเสียง Buzzer ร้องเตือนรัวๆ หากตรวจพบวัตถุด้านข้าง **พร้อมกับ** มีการกดปุ่มเปิดสัญญาณไฟเลี้ยว

4. **Independent System Toggle — สวิตช์ควบคุมการทำงานแยกอิสระ**
   * สามารถเปิด/ปิดระบบ ACC, FCM และ BSM/LCDN แยกกันได้แบบเรียลไทม์ผ่าน DIP Switch 3 ช่อง

---

## ⚙️ สถาปัตยกรรมระบบและ RTOS (System & RTOS Architecture)

### โครงสร้าง FreeRTOS Tasks
| Task Name | Priority | Period / Trigger | หน้าที่การทำงาน |
| :--- | :---: | :---: | :--- |
| `Task_FCM_Safety` | **4 (Highest)** | Event / 20ms | ตรวจสอบระยะวิกฤตด้านหน้า สั่งเตือนและตัดความเร็วฉุกเฉินทันที |
| `Task_SensorRead` | **3 (High)** | 20ms (`vTaskDelayUntil`) | อ่านค่า Ultrasonic, IR Sensor, Potentiometer และสถานะสวิตช์ |
| `Task_ACC_Physics` | **3 (High)** | 50ms | คำนวณความเร็วจำลองของรถและปรับความเร็วตามระยะห่างคันหน้า |
| `Task_BSM_LCDN` | **2 (Medium)** | Event Group | ตรวจสอบเงื่อนไขจุดอับสายตาร่วมกับปุ่มไฟเลี้ยว เพื่อคุม LED และ Buzzer |
| `Task_OLED_Display` | **1 (Low)** | 100ms | อัปเดตข้อมูลความเร็ว สถานะระบบ และคำเตือนบนหน้าจอ OLED |

### กลไก RTOS และ Communication ที่ใช้
* **Message Queue:** ส่งข้อมูลระยะทางและความเร็วระหว่าง `Task_SensorRead`, `Task_ACC_Physics` และ `Task_OLED_Display`
* **Mutex (Mutual Exclusion):** ป้องกันการชนกันของข้อมูล (Race Condition) ขณะเข้าถึงบัสสื่อสาร **I2C** ของหน้าจอ OLED
* **Event Groups:** ตรวจสอบเงื่อนไขร่วมกันระหว่าง `BIT_BLIND_SPOT_DETECTED` และ `BIT_TURN_SIGNAL_ON` สำหรับระบบ LCDN
* **Software Timer:** ควบคุมจังหวะการกะพริบของ LED และเสียง Buzzer โดยไม่บล็อกการทำงานของ Task หลัก

---

## 🛠️ อุปกรณ์ฮาร์ดแวร์ (Hardware Components)

| ประเภท | ชื่ออุปกรณ์ | จำนวน | หน้าที่ในระบบ |
| :--- | :--- | :---: | :--- |
| **Microcontroller** | ESP32-WROOM-32 (DevKit V1) | 1 | หน่วยประมวลผลหลัก รัน FreeRTOS |
| **Sensor** | Ultrasonic Sensor (HC-SR04) | 1 | วัดระยะห่างด้านหน้า (ACC & FCM) |
| **Sensor** | IR Obstacle Avoidance Sensor | 1 | ตรวจจับวัตถุด้านข้าง (BSM & LCDN) |
| **Input** | Rotary Potentiometer (10kΩ) | 1 | ปรับตั้งความเร็วเป้าหมายของระบบ ACC |
| **Input** | 3-Position DIP Switch | 1 | เปิด/ปิด ระบบ ACC, FCM และ BSM แยกอิสระ |
| **Input** | Tactile Push Button | 1 | จำลองการเปิดสัญญาณไฟเลี้ยว |
| **Actuator/Output** | 0.96" OLED Display (SSD1306 I2C) | 1 | หน้าปัดแสดงผลความเร็วและสถานะระบบ |
| **Actuator/Output** | Active Piezo Buzzer | 1 | ส่งเสียงแจ้งเตือนตามระดับอันตราย |
| **Actuator/Output** | Warning LED (สีส้ม/แดง) + R 220Ω | 1 | ไฟสัญลักษณ์เตือนจุดอับสายตา |

---

## 🔌 ตารางการต่อขา (Pinout Configuration)

| อุปกรณ์ (Component) | ขาอุปกรณ์ (Pin) | ขา ESP32 (GPIO) | โปรโตคอล / โหมด (Mode) |
| :--- | :--- | :---: | :--- |
| **OLED Display** | SDA / SCL | `GPIO 21` / `GPIO 22` | I2C Communication |
| **HC-SR04 (หน้า)** | TRIG / ECHO | `GPIO 5` / `GPIO 18` | Digital Output / Input |
| **IR Sensor (ข้าง)** | OUT | `GPIO 19` | Digital Input (Active Low) |
| **Potentiometer** | SIG (ขากลาง) | `GPIO 34` | ADC1 Input (12-bit) |
| **DIP Switch 1 (ACC)** | Pin 1 | `GPIO 13` | `INPUT_PULLUP` |
| **DIP Switch 2 (FCM)** | Pin 2 | `GPIO 14` | `INPUT_PULLUP` |
| **DIP Switch 3 (BSM)** | Pin 3 | `GPIO 27` | `INPUT_PULLUP` |
| **ปุ่มไฟเลี้ยว** | Pin A | `GPIO 26` | `INPUT_PULLUP` |
| **Warning LED** | Anode (+) | `GPIO 25` | Digital / PWM Output |
| **Active Buzzer** | Signal (+) | `GPIO 33` | Digital / PWM Output |

---

## 🧪 ขั้นตอนการทดลองและสาธิต (Demo & Testing Scenarios)

1. **ทดสอบ ACC (Speed Control):** เปิดสวิตช์ `ACC = ON` ไม่บังเซนเซอร์ด้านหน้า แล้วหมุน Potentiometer ตั้งความเร็วไว้ที่ `80 km/h` สังเกตตัวเลขความเร็วบนจอ OLED ค่อยๆ ไต่ระดับจนคงที่
2. **ทดสอบ ACC (Distance Follow):** นำมือมาวางขวางหน้า HC-SR04 ในระยะ `20–40 cm` ความเร็วจะลดลงอัตโนมัติตามระยะห่าง และเร่งกลับคืนเมื่อนำมือออก
3. **ทดสอบ FCM (Warning & Emergency Brake):**
   * ขยับมือเข้ามาที่ระยะ `10–20 cm` หน้าจอจะขึ้น **`FCM WARNING!`** พร้อมเสียง Buzzer เตือนเป็นจังหวะ
   * พุ่งมือเข้าชิดเซนเซอร์ (`< 10 cm`) ความเร็วจะถูกตัดเหลือ **`0 km/h` ทันที** พร้อมขึ้น **`FCM BRAKE!`**
4. **ทดสอบ BSM และ LCDN:**
   * นำมือบัง IR Sensor ด้านข้าง ไฟ LED สีส้มจะติดสว่างค้าง (`BSM Active`)
   * กดปุ่มไฟเลี้ยวค้างไว้ขณะมีมือบัง IR Sensor ไฟ LED จะกะพริบถี่และ Buzzer ร้องเตือน (`LCDN ALERT!`)
5. **ทดสอบการปิดระบบ (Override):** โยก DIP Switch ปิด `FCM = OFF` แล้วทดสอบพุ่งมือเข้าใกล้เซนเซอร์ด้านหน้า เพื่อเปรียบเทียบการทำงานเมื่อไม่มีระบบช่วยเบรก

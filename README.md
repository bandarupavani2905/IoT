# IoT
IoT-Based Smart Agriculture Monitoring System uses sensors and an ESP32 to track soil moisture, temperature, humidity, and light. Data is sent to the cloud for visualization and alerts. Farmers receive notifications for critical conditions, helping improve crop care and productivity with real-time insights.
Here’s a **complete solution** for **Problem Statement 4 – Smart Monitoring System** (Agriculture) that meets all submission requirements and is ready to use in your report/GitHub.


## 📌 **1. Sensor Selection & Justification**

| Sensor                          | Measures           | Why it’s needed                                 |
| ------------------------------- | ------------------ | ----------------------------------------------- |
| **Soil Moisture (capacitive)**  | Soil water content | Reliable, low corrosion, prevents over-watering |
| **Temperature (DHT22 / SHT31)** | Air temp           | Crop growth depends on temperature              |
| **Humidity (DHT22 / SHT31)**    | Air humidity       | Affects plant transpiration & disease risk      |
| **Light Sensor (BH1750)**       | Light intensity    | Helps measure sunlight exposure                 |

---

## 🏗️ **2. System Architecture Diagram**

```
[Sensors]
   ↓
[ESP32 / MCU Gateway]
   ↓ Wi-Fi / 4G
[Cloud Platform]
   ├─ Database
   ├─ Dashboard
   └─ Alerts Module
        ↓
Farmers → SMS/Email/Push
```

---

## 🔁 **3. Data Flow (Sensor → Gateway → Cloud)**

1. **Sensor Layer**

   * Sensors collect environmental data every fixed interval (e.g., 5 min)
   * ESP32 reads all sensors via GPIO/ADC

2. **Gateway Logic (ESP32)**

   * Pre-processes data
   * Checks for critical threshold breaches
   * Sends data in JSON to cloud

3. **Cloud Layer**

   * Receives data at **API endpoint**
   * Stores it in database (time-series)
   * Feeds dashboard graphs
   * Triggers alert logic

---

## ⚡ **4. Alert Logic**

Edge or cloud logic checks:

```
if soil_moisture < 30%:
    trigger irrigation alert

if temp > 40°C:
    trigger heat alert

if humidity < 25%:
    trigger humidity alert
```

* **Edge Alert:** Local decision and immediate alert if connected.
* **Cloud Alert:** Evaluates trends (e.g., 3 consecutive low moisture readings) and sends SMS/Email/Push.

---

## 📊 **5. Sample JSON Output**

```json
{
  "timestamp": "2026-02-07T14:25:00Z",
  "soil_moisture": 27.4,
  "temperature": 34.5,
  "humidity": 48.2,
  "light": 785,
  "alerts": ["Irrigation needed"]
}
```

---

## 📈 **6. Sample Dashboard Widgets**

✔ **Real-time gauge** – Soil moisture
✔ **Time graph** – Temperature over last 24 hrs
✔ **Color alert panel** – Shows active alerts
✔ **Light intensity trend** – To plan shading/coverage

Example panels:

* Soil Moisture (%)
* Temperature (°C)
* Humidity (%)
* Light (Lux)
* Alert Log

---

## 🧠 **7. Practical Considerations**

✔ Use solar + battery for remote deployment
✔ ESP32 supports deep sleep → energy saving
✔ LoRa / 4G for long range or remote sites
✔ Dashboard via ThingsBoard / Grafana / Node-RED

---

## ✅ Evaluation Focus Covered

| Requirement           | Completed                      |
| --------------------- | ------------------------------ |
| IoT architecture      | ✔ System diagram + description |
| Practical feasibility | ✔ Sensor choices + power       |
| Edge–Cloud logic      | ✔ Data flow + alert logic      |



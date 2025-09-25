🧩 Problem Title
Battery Temperature Safety System for Electric Vehicles Using Microwatt CPU

📝 Problem Description
Electric vehicles (EVs) rely on high-capacity lithium-ion batteries, which are sensitive to temperature. 
Overheating can lead to reduced battery life, performance degradation, or even thermal runaway—a serious safety hazard. Therefore, EVs require a real-time, reliable, and energy-efficient temperature monitoring system.
Traditional systems often use large microcontrollers or processors that consume more power and area than necessary. The challenge is to build a compact, low-power embedded system using the Microwatt CPU core to monitor battery temperature, trigger alerts, and activate cooling mechanisms when needed.

✅Here’s a simple and clear solution for the  problem:
 ✅ Solution: Battery Temperature Monitoring System for EVs

We will build a small system using the Microwatt CPU to monitor the temperature of an electric vehicle’s battery. The system uses a temperature sensor to measure heat and alerts the vehicle if the battery gets too hot.

 🔧 How It Works

1. Sensor reads temperature from the battery.
2. Microwatt CPU checks the temperature every second.
3. If the temperature is above a safe limit (like 45°C), the CPU:
   - Sends a warning message.
   - Turns on a cooling fan or warning light using a GPIO pin.
4. If the temperature is normal, the system stays quiet.
5. The CPU sleeps between checks to save power.

 🔌 What is Need

1. Microwatt CPU core (small and low-power)
2. TMP102 temperature sensor(connected via I²C)
 3.I²C controller(to talk to the sensor)
 4.UART (to send messages)
  5.GPIO (to control fan or LED)
   
Block diagram:
+---------------------+
|   Microwatt CPU     |
+---------------------+
         |
         | AXI
         v
+---------------------+       +---------------------+
|   I²C Controller     |<---->|   TMP102 Sensor      |
+---------------------+       +---------------------+
         |
         v
+---------------------+
|     UART Module      | --> Serial Logging
+---------------------+
         |
         v
+---------------------+
|     GPIO Alerts      | --> Fan / LED
+---------------------+
 
 Advantages :

Low power: Saves battery energy
Small size: Fits inside EV systems
Accurate: Uses a calibrated sensor
Safe: Warns before overheating happens


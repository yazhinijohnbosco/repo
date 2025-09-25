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

Progam:
#include "i2c.h"
#include "uart.h"
#include "gpio.h"
#include "delay.h"

#define TMP102_ADDR 0x48        // I²C address of TMP102 sensor
#define TEMP_REG    0x00        // Temperature register
#define TEMP_LIMIT  45.0        // Safe temperature limit in Celsius

// Function to read temperature from TMP102 sensor
float read_temperature() {
    uint8_t data[2];
    i2c_read(TMP102_ADDR, TEMP_REG, data, 2);  // Read 2 bytes from sensor

    int16_t raw = (data[0] << 4) | (data[1] >> 4);  // Combine bytes
    if (raw & 0x800) raw |= 0xF000;                // Sign extension for negative values

    return raw * 0.0625;  // Convert to Celsius
}

int main() {
    uart_init();   // Initialize UART for logging
    i2c_init();    // Initialize I²C for sensor communication
    gpio_init();   // Initialize GPIO for alert control

    while (1) {
        float temp = read_temperature();  // Get current temperature
        uart_printf("Battery Temp: %.2f °C\n", temp);  // Log temperature

        if (temp > TEMP_LIMIT) {
            uart_printf("Warning: Overheat detected!\n");
            gpio_set(0);  // Turn on cooling fan or warning LED
        } else {
            gpio_clear(0);  // Turn off alert
        }

        delay_ms(1000);  // Wait 1 second before next reading
    }
}
 
 Advantages :

Low power: Saves battery energy
Small size: Fits inside EV systems
Accurate: Uses a calibrated sensor
Safe: Warns before overheating happens


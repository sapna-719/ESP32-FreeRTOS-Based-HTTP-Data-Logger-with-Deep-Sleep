# ESP32 FreeRTOS-Based HTTP Data Logger with Deep Sleep

An advanced, multitasking, low-power IoT telemetry system built on the ESP32 microcontroller using FreeRTOS. The system runs independent concurrent tasks to handle real-time sensor sampling from DHT22/MQ135 sensors and handles asynchronous HTTP cloud data streaming over Wi-Fi, before safely orchestrating a system-wide Deep Sleep cycle.

##  Key Architectural Features
* **FreeRTOS Multitasking:** Runs independent, prioritized threads for sensor sampling and network handling.
* **Thread-Safe Data Handling:** Utilizes FreeRTOS Queues to safely pass telemetry structures between tasks.
* **Safe Deep Sleep Coordination:** Uses FreeRTOS Binary Semaphores to ensure the ESP32 only enters deep sleep *after* network transmissions are fully completed, preventing data corruption.
* **Non-Blocking Network Client:** Implements an asynchronous HTTP engine to bundle sensor parameters into optimized JSON payloads.

##  Low-Power Cycle Configuration
* **Awake Window:** Dynamic (System automatically sleeps the millisecond the HTTP post is confirmed).
* **Deep Sleep Duration:** 40 Seconds (Configured via internal RTC timer).

##  Repository Structure
1. `ESP32_FreeRTOS_Sleep_Logger.ino` - Multi-threaded firmware code with low-power management.
2. `README.md` - Technical overview and deployment instructions.

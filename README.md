## Johan Johnson

Computer Engineering — University of Central Florida, B.S. August 2026.

I build embedded systems: firmware in C on STM32 and ESP32, real-time scheduling,
sensor integration, and machine learning small enough to run on the microcontroller
itself.

### What I'm working on

**[Multi-Sensor Liquid Identification System](https://github.com/JohanJ0318/multi-sensor-liquid-id)**
· `C` `STM32G431` `Kotlin` `scikit-learn`
A probe that identifies liquids in real time. Conductivity, mass and temperature go in;
kNN and nearest-centroid classifiers run **on the MCU** — no cloud, no phone-side
inference — and the result lands on an OLED and a Kotlin/BLE Android app. The model is
compiled to a plain C header by my own exporter, so there's no ML runtime on the device.
100% held-out accuracy across six liquids, with an explicit *Unknown* path for anything
it hasn't seen.

**[Real-Time Doctor's Office System](https://github.com/JohanJ0318/realtime-doctors-office-esp32)**
· `ESP32` `FreeRTOS` `ESP-IDF`
Medical-imaging patient flow under hard real-time deadlines. Four FreeRTOS tasks with
priority preemption, an ISR-driven check-in path, and five synchronization primitives
guarding a 200-patient queue. Ultrasonic patient positioning runs at the highest priority
because it's the life-safety path. Every deadline verified with a logic analyzer.

### Tools

`C` · `Python` · `Kotlin` · `Assembly` · `Verilog` · `SQL` · `JavaScript`
STM32CubeIDE · ESP-IDF · FreeRTOS · Android Studio · scikit-learn · Git

### Reach me

[johanjohnson0318@gmail.com](mailto:johanjohnson0318@gmail.com) ·
[LinkedIn](https://linkedin.com/in/johan-johnson)

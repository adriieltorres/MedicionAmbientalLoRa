# Sistema de Medición Ambiental Remota con LoRa (915 MHz) y ESP32

Sistema de telemetría inalámbrica de bajo consumo para el monitoreo ambiental remoto de **temperatura, presión atmosférica y humedad relativa**, junto con el estado de batería y calidad de enlace (RSSI). 

Desarrollado como Proyecto de Aprendizaje Basado en Problemas (ABP) integrando las cátedras de **Sistemas de Comunicación**, **Teoría de las Comunicaciones** e **Instrumental y Mediciones Electrónicas** en la Facultad de Ciencias Exactas, Físicas y Naturales (FCEFYN) — **Universidad Nacional de Córdoba (UNC)**.

---

## Arquitectura del Sistema

El sistema sigue una topología punto a punto utilizando modulación **LoRa (Chirp Spread Spectrum)** en la banda ISM sin licencia de **915 MHz**:

[Sensor BME280 (I2C)] ──> [Nodo Remoto: ATmega328P + RFM95] 
                                      │
                             Enlace LoRa 915 MHz
                          (SF7, BW 125 kHz, CR 4/5)
                                      ▼
                      [Gateway: Heltec Wireless Tracker]
                          (ESP32-S3 + SX1262 + TFT)
                             │                 │
                   Visualización Local     Wi-Fi (TLS)
                   (Pantalla ST7735)           ▼
                                    [Blynk Cloud (Web/App)]

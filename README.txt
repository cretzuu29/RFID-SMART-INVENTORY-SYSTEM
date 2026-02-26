# Smart RFID Inventory & Access Control System

Sistem "end-to-end" de identificare și inventariere live care conectează un microcontroler Arduino cu o bază de date interactivă în Microsoft Excel, folosind un script Python (xlwings) ca punte de legătură.

## 🚀 Funcționalități
* **Comunicare Serială Bidirecțională:** Arduino trimite UID-ul cardului, iar PC-ul răspunde cu datele produsului.
* **Live Excel Sync:** Scriptul Python scrie și citește date din fișierul Excel **în timp real**, în timp ce acesta este deschis.
* **Prevenirea Duplicatelor (Single Entry):** Tag-urile noi sunt adăugate automat o singură dată în baza de date cu statusul "NOU".
* **Interfață Interactivă:** Actualizează automat câmpul de căutare (GUI) din Excel la fiecare scanare fizică.
* **Feedback Vizual Instantaneu:** Afișare pe LCD (Nume, Locație, Preț, Cantitate) și semnalizare cu LED-uri (Verde = Găsit, Roșu = Produs Nou).

## 🛠️ Tehnologii Utilizate
* **Hardware:** Arduino Mega 2560, Modul RFID RC522 (SPI), Display LCD 1602 (I2C), LED-uri.
* **Software:** C/C++ (Arduino IDE), Python 3.
* **Librării Python:** `pyserial`, `xlwings`.

## 🔌 Schema de Conectare (Arduino Mega)
| Componentă | Pini Arduino Mega |
| :--- | :--- |
| **Senzor RC522** | SDA (9), SCK (52), MOSI (51), MISO (50), RST (8) |
| **Display LCD I2C**| SDA (20), SCL (21) |
| **LED Verde** | Pin 5 |
| **LED Roșu** | Pin 4 |

## ⚙️ Cum se rulează
1. Se încarcă fișierul `.ino` pe placa Arduino.
2. Se deschide fișierul Excel (cu macro-uri activate).
3. Se rulează scriptul Python `main.py` pentru a inițializa conexiunea serială și legătura cu Excel.
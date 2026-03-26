# RFID Based Attendance System using Arduino

## Overview

This project is an RFID-based attendance system that records student entry and exit along with time. It identifies users using RFID cards and logs their attendance data in a structured format via serial communication.

---

## Components Used

* Arduino Uno
* RFID Module (MFRC522)
* RFID Cards/Tags
* Jumper Wires
* Breadboard

---

## Working Principle

* Each student has a unique RFID card.
* When the card is scanned, the system reads its UID.
* The UID is matched with stored user data.
* If matched:

  * If the student is outside → mark Time In
  * If already inside → mark Time Out
* If not matched:

  * Mark as Unknown user

---

## Features

* Entry and Exit tracking
* Time logging using millis()
* User identification using UID
* Serial-based data output (can be connected to Excel or database)
* Handles multiple users

---

## Code Logic

1. Initialize RFID module and serial communication
2. Detect RFID card
3. Read UID from card
4. Match UID with stored user list
5. Check user status (inside/outside)
6. Print structured data:

   * Serial Number
   * Card UID
   * Roll Number
   * Name
   * Time In
   * Time Out
   * Status

---

## Data Output Format

Serial Number, RFID Card Number, Roll Number, Name, Time In, Time Out, Status

---

## Pin Configuration

| Component | Arduino Pin |
| --------- | ----------- |
| SDA (SS)  | 10          |
| RST       | 9           |
| MOSI      | 11          |
| MISO      | 12          |
| SCK       | 13          |

---

## Applications

* School and college attendance
* Office entry/exit system
* Secure access systems
* Event tracking

---

## Future Improvements

* Add real-time clock (RTC) for accurate time
* Store data in database or cloud
* Add LCD display for user feedback
* Integrate face recognition for security
* Mobile app integration

---

## Learning Outcome

This project helps in understanding:

* RFID communication
* Serial data handling
* Real-time logic building
* Embedded system design

---

## Author

Satyam Soni
BTech CSE (AI/ML) | Robotics and IoT Enthusiast

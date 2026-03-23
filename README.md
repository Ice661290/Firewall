# Enhanced Firewall Simulator 🛡️

This project is a **Firewall simulation** designed to study the fundamental principles of Network Security. The program simulates data traffic and inspects these packets based on predefined Rules to decide whether to **"Allow"** or **"Block"** them

---

## (Program Output Screenshot Placeholder)

![Ex](https://github.com/user-attachments/assets/1a29cca0-c7bc-424b-8f66-80c9a3a3cce9)

Note: This will be displayed on the Terminal.

<img width="528" height="162" alt="Screenshot 2026-01-29 095200" src="https://github.com/user-attachments/assets/3d2a150c-b414-4ed7-b08c-4b3560a42a3e" />

---

## 🙏 Credits
This project was developed and modified from the original source code by **Laaguidi**.
We would like to express our gratitude to the author for sharing the source code as a valuable educational resource.

🔗 **Original Source Code:** [Simple-Firewall-Python by Laaguidi](https://github.com/Laaguidi/Simple-Firewall-Python)

---

## 🧱 Firewall

is a computer network security system that acts as a "gatekeeper," monitoring and controlling incoming and outgoing network traffic. It decides whether to allow or block specific traffic based on a defined set of security rules established by the system administrator.

### ✅ Benefits of a Firewall
1.  **Prevents Unauthorized Access:** Filters out untrusted users or IP addresses from the system.
2.  **Prevents Cyberattacks:** Helps mitigate risks from various types of attacks, such as DDoS Attacks or Port Scanning.
3.  **Monitors and Logs Activities:** Stores network traffic data (Traffic Logs) for retrospective analysis when anomalous events occur.

### ⚙️ Working Principle
This project utilizes basic **Packet Filtering** and **Stateful Inspection** principles:
1.  **Input:** Receives the IP Address and Port attempting to connect.
2.  **Process:** Inspects the data against:
    * **Rule Base:** Basic rules defining which IPs/Ports are allowed.
    * **Blacklist:** Checks if the IP is on the blacklist.
    * **Behavior Analysis:** Analyzes frequency behavior (Rate Limiting).
3.  **Output:** Decides whether to Allow/Block and records the result in a Log File.

---

## 🛠️ Tools
* **Language:**
  * Python 3.14.2
 
    <a href="https://www.python.org/downloads//"><img width="580" height="164" alt="python-logo" src="https://github.com/user-attachments/assets/44d88354-d3a9-49ac-a94c-4b82c77f963c" />

* **IDE/Editor:**
  * vscode (Visual Studio Code)
 
    <a href="https://code.visualstudio.com/"><img width="300" height="168" alt="images__1_-removebg-preview" src="https://github.com/user-attachments/assets/e892f208-18b5-4a2e-acad-ef053256ea20" />

       * **VS Code Extensions:**
         
         * Python (Microsoft.com)

---

## 🚀 Features & Improvements
This project builds upon the foundational code by adding advanced security features to closely simulate real-world operations:

### 1. Enhanced Logging System
* **What we did:** Added a function to log all traffic to a file and implemented an **Auto-clear Logs** 
* **Principle:** Records all traffic into a `firewall_log.txt` file, including Timestamps and severity levels. The **Auto-clear Logs system** runs every time the program restarts to prevent data overlapping and make reading the latest logs easier.
* **Benefit:** Enables administrators to conduct retrospective reviews (Audit Trail), analyze attack patterns, and use the data for troubleshooting or as evidence in Digital Forensics.

### 2. DDoS (Rate Limiting)
* **What we did:** Added the `check_rate_limit()` function.
* **Principle:** Monitors the number of requests from the same IP within a specified timeframe (e.g., no more than 2 requests in 10 seconds). If the limit is exceeded, the IP is blocked immediately.
* **Benefit:** Prevents Brute Force or DDoS Flood attacks.

### 3. Blacklist System
* **What we did:** Added the `is_blacklisted()` function and a Blacklist table.
* **Principle:** Instantly blocks IPs with a bad reputation (e.g., Known Malicious IPs) without passing them through other rule checks (Critical Block).
* **Benefit:** Enhances Performance Optimization by immediately severing connections from known threats, reducing the CPU resources needed to process other rules.

### 4. GUI Implementation
* **What we did:** Designed a Graphical User Interface using `Tkinter`
* **Principle:**
    * Real-time Log display screen (color-coded by status: Green = Allowed, Yellow = Blocked, Red = Dangerous).
    * Blacklist table display.
    * Start/Stop buttons for operational control.
    * Automatically centers the window on the screen.
* **Benefit:** Allows users to see a clear and easily understandable overview of Network Traffic (Data Visualization)—which is much better than reading plain Text Logs—and provides more convenient program control.

---






# Real-Time Network Analysis Dashboard

A real-time network traffic analysis and monitoring tool built with Python, Flask, and Scapy. This application continuously sniffs network packets on your system, detects anomalies, identifies network bottlenecks, and visualizes the data through an interactive web dashboard.

## 🚀 Features

- **Real-Time Packet Sniffing**: Captures active network traffic using Scapy and logs packet details (Source/Destination IP, Ports, Protocol, Size, etc.).
- **Anomaly Detection**:
  - **DDoS Attacks**: Detects high-frequency requests from single IP addresses.
  - **Brute-Force Attacks**: Identifies excessive failed connection attempts (e.g., multiple TCP SYN flags).
  - **Malware Activity**: Flags traffic directed to known suspicious or blocklisted IP addresses.
- **Bottleneck Detection**:
  - **Packet Loss**: Monitors the ratio of incomplete packets.
  - **High Latency**: Calculates average latency and flags delays over 200ms.
  - **High Bandwidth Usage**: Detects excessive data transfer exceeding set thresholds.
  - **Connection Timeouts**: Identifies multiple failed connection attempts from a source.
- **Web Dashboard**: A Flask-powered front-end with live tables and graphs to view captured packets, detected anomalies, and network bottlenecks.

## 🛠️ Tech Stack

- **Backend**: Python 3.x, Flask
- **Packet Sniffing**: Scapy
- **Database**: MySQL, `mysql-connector-python`
- **Frontend**: HTML, CSS, JavaScript (via Flask templates)

## 📋 Prerequisites

Before running this project, ensure you have the following installed:
1. [Python 3.x](https://www.python.org/downloads/)
2. [MySQL Server](https://dev.mysql.com/downloads/mysql/)
3. [Npcap](https://npcap.com/#download) (For Windows users. Make sure to check **"Install Npcap in WinPcap API-compatible Mode"** during installation).

## ⚙️ Installation & Setup

1. **Clone the repository**
   ```bash
   git clone <your-repository-url>
   cd <repository-directory>
   ```

2. **Install Python dependencies**
   ```bash
   pip install flask scapy mysql-connector-python
   ```

3. **Setup the Database**
   Open your MySQL client and create the required database:
   ```sql
   CREATE DATABASE network_analysis;
   ```
   *Note: The application will automatically generate the required tables (`packets`, `anomaly_logs`, `bottleneck_logs`) when you run the script.*

4. **Configure MySQL Credentials**
   Open `network.py` and modify the `get_connection()` function (around Line 12) to match your MySQL database user and password:
   ```python
   def get_connection():
       return mysql.connector.connect(
           host='localhost',
           user='root', # Your MySQL username
           password='password', # Your MySQL password
           database='network_analysis'
       )
   ```

5. **Configure Network Interface**
   Open `network.py` and navigate to the `start_sniffing()` function (around Line 277). Update the `iface` argument to match the network interface you want to monitor (e.g., `'Wi-Fi'` or `'Ethernet'`):
   ```python
   def start_sniffing():
       sniff(iface='Wi-Fi', prn=packet_callback, filter='ip', store=0)
   ```

## 💻 Usage

> **⚠️ IMPORTANT:** Because the application captures live network packets, the script **must be run with Administrator / Root privileges**.

1. Open your Command Prompt, PowerShell, or Terminal as an **Administrator**.
2. Navigate to the project directory.
3. Run the Flask application:
   ```bash
   python network.py
   ```
4. Open your web browser and navigate to `http://localhost:5000` to view the dashboard.

## 📁 Project Structure

```text
├── network.py             # Main Flask application and packet sniffing logic
├── SQL_QUERY/             # Contains raw SQL queries for database management
│   └── network.sql        
├── templates/             # HTML templates for the Web Dashboard
│   ├── packets.html                 
│   ├── anomalies_bottlenecks.html    
│   └── graph.html                   
└── README.md              # Project Documentation
```

## ⚠️ Disclaimer
This tool is built for educational and internal network monitoring purposes. Always ensure you have explicit permission to sniff and analyze traffic on the network you are monitoring.

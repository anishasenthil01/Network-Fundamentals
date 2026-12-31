# Basics of Computer Networks

## 1. What is a Computer Network?

A computer network is a group of two or more devices connected together to communicate and share information, files and resources.

**Examples:**
- Computers connected in an office.
- Mobile phones connected through Wi-Fi.
- Servers communicating over the internet.

## 2. Components of Data Communication

Data communication requires five essential components:

| Component | Meaning |
|---|---|
| Message | Information being shared, such as text, images, audio or video. |
| Sender | Device that sends the information. |
| Receiver | Device that receives the information. |
| Transmission Medium | Path through which data travels, such as cables or radio waves. |
| Protocol | Rules that allow devices to communicate with each other. |

**Example:** When sending a message from one computer to another:
- Sender: First computer
- Message: Text or file
- Medium: Wi-Fi or Ethernet cable
- Receiver: Second computer
- Protocol: Rules used for communication.

**Important:** Without protocols, connected devices cannot properly exchange data.

## 3. Modes of Data Transmission

Data transmission modes describe the direction in which information travels between two devices.

### A. Simplex Mode

Communication happens in only one direction. One device sends data, and the other receives it.

**Examples:**
- Keyboard to computer
- Radio broadcasting

**Advantage:** Entire channel capacity is available for one-way communication.

**Limitation:** No two-way communication or feedback.

### B. Half-Duplex Mode

Communication happens in both directions, but only one device can transmit at a time.

**Example:** Walkie-talkie.

**Advantage:** Both devices can send and receive data.

**Limitation:** Devices must take turns, which can cause delays.

### C. Full-Duplex Mode

Communication happens in both directions simultaneously. Both devices can send and receive data at the same time.

**Example:** Telephone or video call.

**Advantage:** Faster and continuous two-way communication.

**Limitation:** Requires the communication system to support simultaneous transmission in both directions.

### Quick Revision

| Mode | Direction | Example |
|---|---|---|
| Simplex | One-way | Keyboard |
| Half-Duplex | Two-way, one at a time | Walkie-talkie |
| Full-Duplex | Two-way, simultaneously | Telephone |

## 4. Network Devices

Network devices help connect systems, transfer data and manage network communication.

### 1. Router
Connects different networks and forwards data packets using IP addresses.

**Example:** Connecting a home network to the internet.

### 2. Switch
Connects multiple devices within a LAN and forwards frames using MAC addresses.

**Example:** Connecting computers in an office.

### 3. Hub
Connects multiple devices and broadcasts incoming data to all connected ports.

**Note:** Less efficient than a switch because it does not filter traffic.

### 4. Bridge
Connects two LAN segments and filters traffic using MAC addresses.

**Purpose:** Reduces unnecessary network traffic.

### 5. Gateway
Connects networks that may use different protocols or communication systems. It can translate between them.

**Example:** Connecting networks that require different communication methods.

### 6. Access Point (AP)
Allows wireless devices to connect to a wired network through Wi-Fi.

**Example:** Wi-Fi access in an office or college.

### 7. Modem
Converts signals as required by the communication technology used by an ISP connection.

**Purpose:** Helps connect a home or office network to the internet service provider.

### 8. Firewall
Monitors and controls incoming and outgoing network traffic based on security rules.

**Purpose:** Helps prevent unauthorized network access.

## 5. Quick Revision – Network Devices

| Device | Main Function |
|---|---|
| Router | Connects different networks |
| Switch | Connects devices in a LAN |
| Hub | Broadcasts data to all ports |
| Bridge | Connects and filters LAN segments |
| Gateway | Connects different communication systems |
| Access Point | Provides Wi-Fi connectivity |
| Modem | Converts communication signals |
| Firewall | Filters network traffic for security |

## 6. Cybersecurity Relevance

Understanding these fundamentals is important for cybersecurity because:

- Routers and switches help us understand network traffic.
- Firewalls help control unauthorized connections.
- Protocol knowledge helps identify suspicious communication.
- Transmission modes help understand how devices exchange information.
- Network devices are important when investigating security incidents.

**SOC Analyst Connection:** When investigating suspicious network activity, understanding IP addresses, MAC addresses, protocols, routers and firewalls helps identify where communication is happening and whether it is legitimate.

---

## Key Takeaways

- Data communication has five essential components.
- Simplex = One-way communication.
- Half-duplex = Two-way communication, but one at a time.
- Full-duplex = Simultaneous two-way communication.
- Router connects networks; switch connects devices within a LAN.
- Firewall monitors and filters network traffic.

**Status:** Completed – Network Fundamentals: Introduction

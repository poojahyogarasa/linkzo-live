# 🎥 Linkzo Live

A Real-Time Video Conferencing Application built using **WebRTC**, **Socket.IO**, **Node.js**, and **Express.js**.

Linkzo Live enables multiple users to communicate through live video, audio, screen sharing, and messaging directly from their web browsers without requiring any software installation.

---

## 🚀 Features

### 🎬 Real-Time Video Conferencing
- Peer-to-peer video communication using WebRTC
- Multi-participant meeting rooms
- Cross-network connectivity support

### 🎤 Audio Controls
- Mute / Unmute microphone
- Real-time microphone status updates

### 📷 Camera Controls
- Turn camera ON/OFF
- Real-time camera status indicators

### 💬 Real-Time Chat
- Group messaging
- Private messaging
- Message timestamps

### 🖥️ Screen Sharing
- Share screen with participants
- Dynamic track replacement using WebRTC

### 👥 Participant Management
- Live participant list
- Participant count updates
- Join/Leave notifications

### ⭐ Enhanced User Experience
- Focus Mode
- Fullscreen Mode
- Picture-in-Picture (PiP)
- Call Duration Timer

### 🌐 Cross-Network Communication
- ICE Candidate Exchange
- STUN Server Support
- TURN Server Fallback
- NAT Traversal

---

# 🏗️ System Architecture

```text
                    ┌──────────────────┐
                    │ Signaling Server │
                    │ Node.js + Socket │
                    └─────────┬────────┘
                              │
         SDP Offers/Answers & ICE Candidates
                              │
       ┌──────────────────────┴──────────────────────┐
       │                                             │
┌───────────────┐                         ┌───────────────┐
│   Client A    │◄───── WebRTC P2P ─────►│   Client B    │
│   Browser     │                         │   Browser     │
└───────────────┘                         └───────────────┘

          Direct Audio & Video Communication
```

The signaling server is only responsible for exchanging connection information.

After connection establishment, all audio and video streams flow directly between peers.

---

# 🛠️ Technologies Used

| Technology | Purpose |
|------------|----------|
| WebRTC | Peer-to-Peer Communication |
| Node.js | Backend Runtime |
| Express.js | HTTP Server |
| Socket.IO | Signaling Server |
| HTML | User Interface |
| CSS | Styling |
| JavaScript | Client Logic |
| Railway | Cloud Deployment |
| GitHub | Version Control |

---

# 📂 Project Structure

```text
linkzo-live/
│
├── public/
│   ├── index.html
│   ├── meeting.html
│   ├── script.js
│   ├── style.css
│   └── linkzo-logo.png
│
├── server.js
├── package.json
├── package-lock.json
└── README.md
```

---

# 🔄 Communication Workflow

### 1️⃣ User Joins Meeting

- Enter Name
- Enter Room ID
- Connect to Signaling Server

### 2️⃣ Signaling Process

- SDP Offer Exchange
- SDP Answer Exchange
- ICE Candidate Exchange

### 3️⃣ Peer Connection

WebRTC establishes a direct peer-to-peer connection between browsers.

### 4️⃣ Active Communication

- Video Streaming
- Audio Streaming
- Chat Messaging
- Screen Sharing

---

# 🌐 NAT Traversal Strategy

The application supports connectivity across different networks using:

### STUN Servers

Used to discover public IP addresses.

### TURN Servers

Used when direct peer-to-peer communication is blocked.

Fallback relay servers ensure stable communication across restrictive networks.

---

# ⚙️ Installation

## Clone Repository

```bash
git clone https://github.com/poojahyogarasa/linkzo-live.git
```

## Navigate to Project

```bash
cd linkzo-live
```

## Install Dependencies

```bash
npm install
```

## Run Server

```bash
npm start
```

or

```bash
node server.js
```

---

# 🔧 Environment Variables

Create a `.env` file:

```env
METERED_USERNAME=your_username
METERED_CREDENTIAL=your_credential

METERED_USERNAME2=your_backup_username
METERED_CREDENTIAL2=your_backup_credential
```

---

# 📸 Screenshots

## Join Meeting Page

![Join Page](screenshots/join-page.png)

## Meeting Room

![Meeting Room](screenshots/meeting-room.png)

## Chat System

![Chat System](screenshots/chat-panel.png)

## Screen Sharing

![Screen Sharing](screenshots/screen-sharing.png)

---

# 🧪 Testing Results

| Feature | Status |
|----------|---------|
| Join Meeting | ✅ |
| Video Communication | ✅ |
| Audio Communication | ✅ |
| Chat Messaging | ✅ |
| Microphone Control | ✅ |
| Camera Control | ✅ |
| Participant Management | ✅ |
| Screen Sharing | ✅ |
| Focus Mode | ✅ |
| Fullscreen Mode | ✅ |

### Cross-Network Testing

| Test Scenario | Result |
|--------------|---------|
| Same Network Communication | ✅ |
| Different Network Communication | ✅ |
| ICE Candidate Exchange | ✅ |
| TURN Server Fallback | ✅ |
| Video & Audio Stability | ✅ |

---

# 🎯 Key Networking Concepts Demonstrated

- WebRTC Peer-to-Peer Communication
- SDP Negotiation
- ICE Candidate Exchange
- STUN/TURN Servers
- NAT Traversal
- Socket.IO Signaling
- Real-Time Communication Protocols
- Browser Media APIs

---

# 🎓 Academic Information

**Module:** Advanced Computer and Data Networks

**Project:** Real-Time Video Conferencing Application with WebRTC

---

# 🔗 Repository

GitHub Repository:

https://github.com/poojahyogarasa/linkzo-live

---

# 📄 License

This project was developed for educational and research purposes.

---

## ⭐ If you found this project useful, consider giving it a star.

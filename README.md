# 🔐 P2P Encrypted Chat System

<div align="center">

![Java](https://img.shields.io/badge/Java-21-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![JavaFX](https://img.shields.io/badge/JavaFX-21-0078D4?style=for-the-badge&logo=java&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-3.9-C71A36?style=for-the-badge&logo=apache-maven&logoColor=white)
![RSA](https://img.shields.io/badge/Encryption-RSA--2048-00AA44?style=for-the-badge&logo=letsencrypt&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux%20%7C%20macOS-lightgrey?style=for-the-badge)

**A fully decentralized, end-to-end encrypted peer-to-peer chat application built in Java.**  
Two computers communicate directly — no central server, no middleman, no data collection.

[Features](#-features) • [Architecture](#-architecture) • [Installation](#-installation) • [How to Use](#-how-to-use) • [ngrok Guide](#-using-over-the-internet-with-ngrok) • [Security](#-security) • [Project Structure](#-project-structure)

</div>

---

## 📌 Overview

Most messaging apps route your messages through central servers owned by companies — creating privacy risks, potential data breaches, and dependency on third parties. This project solves that problem with a simple but powerful alternative.

**P2P Encrypted Chat** allows two users to:
- Connect **directly** over a TCP socket — no server involved
- Exchange **RSA-2048 public keys** automatically at connection time
- Send messages that are **encrypted before leaving your device**
- Communicate over the internet using **ngrok** tunneling — no router config needed

Built entirely with **standard Java libraries** — no external cryptographic dependencies.

---

## ✨ Features

| Feature | Description |
|---|---|
| 🔒 RSA-2048 Encryption | Every message encrypted with receiver's public key before sending |
| 🌐 No Central Server | Direct TCP socket connection — peer-to-peer architecture |
| 🔑 Automatic Key Exchange | Public keys swapped automatically at connection time |
| 🗺️ Internet Support | Works across cities using ngrok TCP tunneling |
| 💻 JavaFX GUI | Clean, dark-themed interface with real-time status updates |
| 💾 Chat Log Export | Save full session history to a timestamped `.txt` file |
| 🔄 Host / Guest Modes | One app binary works for both roles (host and connecting peer) |
| 🛡️ Pure Java | Only `java.security`, `javax.crypto`, `java.net` — no extra libraries |

---

## 🏗️ Architecture

The system is organized into **4 layers**, each as a separate Java package:

```
┌──────────────────────────────────────────────────────────────┐
│                       UI Layer                               │
│    ConnectController (setup)   ChatController (messaging)    │
├──────────────────────────────────────────────────────────────┤
│                    Network Layer                              │
│    PeerServer (ServerSocket)   PeerClient (Socket)           │
├──────────────────────────────────────────────────────────────┤
│                  Cryptography Layer                           │
│    CryptoManager — RSA-2048 KeyGen · Encrypt · Decrypt       │
├──────────────────────────────────────────────────────────────┤
│                     Data Layer                               │
│    Chat log export (.txt)   In-memory session key storage    │
└──────────────────────────────────────────────────────────────┘
```

### How Messages Are Encrypted

```
SENDER                                          RECEIVER
──────                                          ────────
"Hello Bob"
     │
     ▼
Encrypt with Bob's Public Key
     │
     ▼
"Xk92mNp3...==" ──────────── network ────────► "Xk92mNp3...=="
                                                     │
                                                     ▼
                                             Decrypt with Private Key
                                                     │
                                                     ▼
                                                "Hello Bob" ✅
```

### Key Exchange Protocol

```
Computer A (Host)                              Computer B (Guest)
─────────────────                              ─────────────────
1. Generate KeyPair_A                          1. Generate KeyPair_B
2. Start Hosting (port 5555)
                                               2. Connect to Host
3. Status: "Peer connected!"                   3. Status: "Connected!"
4. Click Exchange Keys
   Send: KEY_EXCHANGE:PublicA ───────────────► Store PublicA
                                               4. Click Exchange Keys
   Store PublicB ◄─────────────────────────── Send: KEY_EXCHANGE:PublicB
5. CHAT WINDOW OPENS ✅                        5. CHAT WINDOW OPENS ✅
```

---

## 🛠️ Tech Stack

| Component | Technology |
|---|---|
| Language | Java 21 (LTS) |
| UI Framework | JavaFX 21 |
| Build Tool | Apache Maven 3.9 |
| Networking | `java.net.Socket` / `ServerSocket` |
| Cryptography | `javax.crypto` / `java.security` (RSA-2048) |
| Encoding | `java.util.Base64` |
| Internet Tunneling | ngrok (optional, free) |

---

## 📋 Requirements

Before you begin, make sure you have the following installed:

- **Java JDK 21** or higher → [Download from Adoptium](https://adoptium.net)
- **Apache Maven 3.9+** → [Download from Apache](https://maven.apache.org/download.cgi)
- **Git** → [Download Git](https://git-scm.com)

Verify your installation:

```bash
java -version
# Expected: openjdk version "21.x.x" or higher

mvn -version
# Expected: Apache Maven 3.x.x
```

---

## 💾 Installation

### Step 1 — Clone the Repository

```bash
git clone https://github.com/bilalegl/P2PChatFX.git
cd P2PChatFX
```

### Step 2 — Download Dependencies

```bash
mvn dependency:resolve
```

Maven will automatically download JavaFX 21 and all required dependencies.

### Step 3 — Build the Project

```bash
mvn clean compile
```

### Step 4 — Run the Application

```bash
mvn javafx:run
```

The application window will open. You are ready to connect!

---

## 🚀 How to Use

### Same Network (LAN) — Quick Test

You can test on a **single computer** using two terminal windows:

**Terminal 1 (Host):**
```bash
cd P2PChatFX
mvn javafx:run
```
→ Go to **Host tab** → Enter port `5555` → Click **Start Hosting**

**Terminal 2 (Guest):**
```bash
cd P2PChatFX
mvn javafx:run
```
→ Go to **Connect tab** → Host IP: `127.0.0.1` → Port: `5555` → Click **Connect**

**Both sides then:**
→ Click **🔑 Exchange Keys with Peer**  
→ Chat window opens automatically on both sides ✅

---

### Two Different Computers (LAN)

1. Find the **host computer's IP address**:
   - Windows: Open CMD → run `ipconfig` → look for **IPv4 Address** (e.g. `192.168.1.5`)
   - Linux/Mac: run `hostname -I`

2. **Computer A** → Host tab → Start Hosting (port `5555`)

3. **Computer B** → Connect tab → Enter Computer A's IP → Click Connect

4. **Both sides** click **🔑 Exchange Keys** → Chat opens ✅

---

## 🌐 Using Over the Internet with ngrok

To chat between **two different cities** (e.g. Islamabad ↔ Karachi), use **ngrok** to create a public tunnel.

### Step 1 — Install ngrok

1. Sign up free at [ngrok.com](https://ngrok.com)
2. Download `ngrok.exe` for Windows
3. Add your authtoken (shown in your ngrok dashboard):

```bash
ngrok config add-authtoken YOUR_TOKEN_HERE
```

### Step 2 — Start the App (Computer A)

```bash
mvn javafx:run
```
→ Host tab → Click **Start Hosting** (port `5555`)

### Step 3 — Open ngrok Tunnel (Computer A — NEW terminal)

```bash
ngrok tcp 5555
```

You will see output like this:

```
Forwarding    tcp://0.tcp.ngrok.io:14523  ->  localhost:5555
```

> 📋 **Copy the address**: `0.tcp.ngrok.io` and port `14523`  
> Send these to Computer B via WhatsApp, email, or any channel.

### Step 4 — Connect (Computer B)

```bash
mvn javafx:run
```
→ Connect tab → Host IP: `0.tcp.ngrok.io` → Port: `14523` → Click **Connect**

### Step 5 — Exchange Keys & Chat

Both sides click **🔑 Exchange Keys** → Chat window opens → Start chatting 🔒

```
Computer B (Karachi)        ngrok Servers         Computer A (Islamabad)
┌───────────────┐          ┌───────────┐          ┌───────────────────┐
│ Connects to   │          │  TCP      │          │ localhost:5555    │
│ 0.tcp.ngrok   │◄────────►│  Tunnel   │◄────────►│ App running       │
│ port: 14523   │          │           │          │                   │
└───────────────┘          └───────────┘          └───────────────────┘
```

> ⚠️ **Note:** On the free ngrok plan, the port number changes every time you restart ngrok. Always share the fresh address with your peer before each session.

---

## 📁 Project Structure

```
P2PChatFX/
├── pom.xml                              ← Maven build configuration
└── src/
    └── main/
        ├── java/
        │   ├── module-info.java         ← JavaFX module declarations
        │   └── com/p2pchat/
        │       ├── MainApp.java         ← Application entry point
        │       ├── controller/
        │       │   ├── ConnectController.java   ← Setup screen logic
        │       │   └── ChatController.java      ← Chat window logic
        │       ├── network/
        │       │   ├── PeerServer.java  ← Host: listens for connections
        │       │   └── PeerClient.java  ← Guest: connects to host
        │       └── crypto/
        │           └── CryptoManager.java  ← RSA key gen, encrypt, decrypt
        └── resources/
            └── com/p2pchat/
                ├── connect.fxml         ← Setup screen UI layout
                └── chat.fxml            ← Chat window UI layout
```

### Key Files Explained

#### `CryptoManager.java`
Handles all cryptographic operations:
- Generates a **2048-bit RSA key pair** on startup
- Encodes the public key as **Base64** for safe network transmission
- `encrypt(text)` — encrypts using the **peer's public key**
- `decrypt(ciphertext)` — decrypts using **your own private key**

```java
// Key generation
KeyPairGenerator generator = KeyPairGenerator.getInstance("RSA");
generator.initialize(2048);
keyPair = generator.generateKeyPair();

// Encrypt outgoing message
Cipher cipher = Cipher.getInstance("RSA/ECB/PKCS1Padding");
cipher.init(Cipher.ENCRYPT_MODE, peerPublicKey);
return Base64.getEncoder().encodeToString(cipher.doFinal(plainText.getBytes("UTF-8")));
```

#### `PeerServer.java`
- Wraps `ServerSocket` — runs on a **background thread** so the UI stays responsive
- Calls `accept()` to wait for incoming connections
- Dispatches messages via `Consumer<String>` callback to `ConnectController` or `ChatController`

#### `PeerClient.java`
- Wraps `Socket` — connects to the host's IP and port
- Same callback design as `PeerServer` for incoming messages

#### `ConnectController.java`
- Manages connection setup screen
- Tracks `iSentMyKey` and `iReceivedPeerKey` flags
- Opens chat window **only when both keys are confirmed** — prevents race conditions
- Exchange Keys button is **disabled until a peer connects**

---

## 🔒 Security

### What Is Protected
- ✅ **Message confidentiality** — all messages encrypted with RSA-2048 before transmission
- ✅ **Private key never leaves the device** — only public keys are exchanged
- ✅ **No server stores your messages** — direct peer-to-peer only
- ✅ **No third-party cryptographic libraries** — uses Java's built-in `javax.crypto`

### Known Limitations
- ⚠️ **No authentication of public keys** — a man-in-the-middle attacker on the network could substitute their own key during the exchange phase. Mitigations such as out-of-band fingerprint verification are planned as future enhancements.
- ⚠️ **RSA message size limit** — RSA-2048 with PKCS#1 padding supports a maximum of **245 bytes** per message. Very long messages are not supported in the current version.
- ⚠️ **No forward secrecy** — the same key pair is used for the entire session. A future version will use ephemeral keys or hybrid AES+RSA encryption.

### Encryption Algorithm Details

| Property | Value |
|---|---|
| Algorithm | RSA |
| Key Size | 2048 bits |
| Padding | PKCS#1 v1.5 |
| Mode | ECB |
| Key Format | X.509 (public), PKCS#8 (private) |
| Transport Encoding | Base64 |
| Security Level | ~112 bits (NIST acceptable through 2030) |

---

## ❓ Troubleshooting

| Problem | Cause | Fix |
|---|---|---|
| `ClassNotFoundException: ConnectController` | Wrong package path in FXML | Open `connect.fxml`, change `fx:controller` to `com.p2pchat.controller.ConnectController`, then run `mvn clean` |
| `Connection refused` | Host hasn't started yet | Make sure Computer A clicks **Start Hosting** before Computer B clicks **Connect** |
| Exchange Keys button is greyed out | Not connected yet | Wait for status to show "Peer connected" — button enables automatically |
| Chat window doesn't open | Only one side exchanged keys | **Both** sides must click **🔑 Exchange Keys** |
| `mvn: command not found` | Maven not installed or not in PATH | Install Maven and add to system PATH. Windows: `winget install Apache.Maven` |
| ngrok: connection refused | App not started before ngrok | Start the app and click **Start Hosting** first, then run `ngrok tcp 5555` |
| ngrok port keeps changing | Free plan behavior | Note and share the new port address at the start of each session |
| Windows Firewall blocking | Port 5555 blocked | Allow Java through Windows Firewall, or try a different port number |

---

## 🔮 Future Enhancements

- [ ] **Hybrid encryption** — RSA for key exchange, AES-256-GCM for message payload (removes 245-byte limit)
- [ ] **Digital signatures** — verify message authenticity and prevent tampering
- [ ] **Key fingerprint verification** — out-of-band comparison to prevent MITM attacks
- [ ] **Group chat** — multi-peer support via relay node
- [ ] **File transfer** — encrypted file sharing over the same socket
- [ ] **QR code key exchange** — scan a QR code instead of manually copying keys
- [ ] **Encrypted chat history** — AES-encrypted local database for persistent logs
- [ ] **Auto peer discovery** — UDP broadcast for finding peers on the same LAN automatically
- [ ] **Mobile client** — Android port using JavaFX for Android or React Native

---

## 📚 References

1. Tanenbaum, A. S. and Wetherall, D. J., *Computer Networks*, 5th ed. Prentice Hall, 2011.
2. Rivest, R. L., Shamir, A., and Adleman, L., "A Method for Obtaining Digital Signatures and Public-Key Cryptosystems," *Communications of the ACM*, vol. 21, no. 2, pp. 120–126, 1978.
3. Diffie, W. and Hellman, M. E., "New Directions in Cryptography," *IEEE Transactions on Information Theory*, vol. 22, no. 6, pp. 644–654, 1976.
4. Oracle Corporation, [Java SE 21 API Documentation — java.net Package](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/net/package-summary.html)
5. Oracle Corporation, [Java SE 21 API Documentation — javax.crypto Package](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/javax/crypto/package-summary.html)
6. ngrok Inc., [ngrok Documentation — TCP Tunnels](https://ngrok.com/docs/tcp/)
7. The Tox Project, [Tox Protocol Specification](https://toktok.ltd/spec.html)

---

<div align="center">

**⭐ If this project helped you, please give it a star on GitHub!**

</div>

# 🤖 SARAS – AI-Powered Robot Car

An intelligent Raspberry Pi-based robot car controlled through Claude Code using the Model Context Protocol (MCP).

SARAS bridges AI and robotics by allowing an AI assistant to interact with physical robot hardware, control motor movements, capture camera images, and retrieve encoder feedback through a Python-based MCP server.

## 🚀 Key Features

- **AI-Powered Control:** Control the robot using natural-language instructions through Claude Code.
- **Motor Control:** Move forward, backward, left, and right.
- **Camera Integration:** Capture images using the Raspberry Pi Camera Module.
- **MCP Integration:** Expose robot hardware functionalities as MCP tools.
- **Encoder Feedback:** Retrieve encoder counts from four motors for movement estimation.
- **Emergency Stop:** Stop all motors immediately.
- **Serial Communication:** Communicate with ESP32/Arduino using USB serial communication at 115200 baud.

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| AI Interface | Claude Code |
| Communication Protocol | Model Context Protocol (MCP) |
| Hardware Platform | Raspberry Pi |
| Microcontroller | ESP32 / Arduino |
| Motor Communication | PySerial |
| Camera | Raspberry Pi Camera Module |
| Image Processing | Pillow |

## 🔧 Hardware Requirements

- Raspberry Pi 4B (or compatible Raspberry Pi)
- Raspberry Pi Camera Module
- ESP32 / Arduino Microcontroller
- DC Motors with Encoders
- Motor Driver
- Robot Chassis
- Battery Power Supply
- USB Serial Connection

Additional hardware listed in the original hardware design includes LiDAR, ToF sensors, and a display.

## 📂 Project Structure

```text
Saras-AI-Robot-Car/
│
├── hardware/
│   ├── __init__.py
│   └── motor.py
│
├── servers/
│   └── robot_server.py
│
├── .mcp.json
├── CLAUDE.md
├── README.md
└── LICENSE
```

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/pijush-pakrashi/Saras-AI-Robot-Car.git
```

### 2. Navigate to the Project Directory

```bash
cd Saras-AI-Robot-Car
```

### 3. Install Dependencies

```bash
pip install pyserial mcp pillow
```

### 4. Configure Hardware

- Connect ESP32/Arduino to Raspberry Pi through USB.
- Configure the correct serial port in `hardware/motor.py`.
- Set the baud rate to 115200.
- Connect the motor controller and Raspberry Pi Camera.

### 5. Test the Camera

```bash
rpicam-jpeg -o /tmp/test.jpg
```

### 6. Start Claude Code

```bash
claude
```

Claude Code will use the MCP configuration from `.mcp.json` to connect with the robot server.

## 🎮 Available Robot Commands

| Command | Function |
|---|---|
| `move()` | Control robot movement |
| `stop()` | Stop all motors |
| `get_encoders()` | Read motor encoder values |
| `reset_encoders()` | Reset encoder counts |
| `capture_image()` | Capture an image using the camera |

## 🔌 Communication Protocol

The robot communicates with its microcontroller using a simple serial protocol.

- `M <left> <right>` – Set motor speeds.
- `S` – Stop motors.
- `RESET` – Reset encoder counters.
- `ENC:<m1>:<m2>:<m3>:<m4>` – Receive encoder feedback.

## 🔮 Future Enhancements

- LiDAR-based obstacle detection and avoidance.
- Voice-controlled robot interaction.
- Real-time object detection using computer vision.
- Autonomous navigation and path planning.
- AI-powered environmental understanding.
- Persistent robot memory and intelligent decision-making.

## ⚠️ Safety Notice

Test the robot in a controlled environment. Always use low motor speeds during initial testing and keep the emergency stop functionality accessible.

## 📜 License

Refer to the LICENSE file for licensing information.

---

**SARAS – Bringing Artificial Intelligence into the Physical World.** 🤖

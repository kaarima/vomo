# vomo

an ESP32 robot you drive by voice, a web page, or a script, with an AI API that works out what you meant. usually.

two parts:

1. **the robot**: an ESP32 + L298N driving two motors, with a little web dashboard
2. **the voice API**: Python + FastAPI, records you, turns it into text with Whisper (on Groq), and makes a command out of it

there's also a Gazebo version: [voice_to_gazebo](https://github.com/kaarima/voice_to_gazebo).

![vomo](vomo.jpeg)

## how it works

```
you talking → AI API (Python) → JSON command
                                    ↓
browser (dashboard) ── WiFi ──→ ESP32 → L298N → motors
```

## part 1: the robot

### hardware

ESP32, L298N motor driver, 2 DC motors with wheels, a chassis, 12 V power, a breadboard and a mess of jumper wires.

### wiring

| ESP32 | what | L298N |
|---|---|---|
| GPIO 26 | IN1 | motor A direction 1 |
| GPIO 27 | IN2 | motor A direction 2 |
| GPIO 25 | ENA | motor A speed |
| GPIO 14 | IN3 | motor B direction 1 |
| GPIO 12 | IN4 | motor B direction 2 |
| GPIO 13 | ENB | motor B speed |
| GPIO 2 | LED | onboard status LED |

### the code (`esp32_robot/`)

- `esp32_robot.ino`: main sketch
- `config.h`: WiFi and pins
- `MotorControl`: talks to the motors
- `Movement`: forward, turn, square, circle, 360° scan
- `Calibration`: so "10 cm" is actually 10 cm
- `VoiceCommand`: reads the JSON commands
- `WebPage`: the dashboard
- `WebServerHandlers`: the HTTP endpoints

### endpoints

all `GET`:

| endpoint | does |
|---|---|
| `/` | dashboard |
| `/forward`, `/backward`, `/left`, `/right` | guess |
| `/stop` | stops everything |
| `/led` | toggles the LED |
| `/special` | square pattern |
| `/scan` | 360° spin |
| `/voice` | runs a voice command JSON |
| `/calibrate_distance`, `/calibrate_rotation` | starts calibration |
| `/calibrate_submit` | send your measurements |
| `/get_calibration` | get calibration data |

### setup

1. install `ArduinoJson` in the Arduino library manager (WiFi and WebServer come with the ESP32 core)
2. put your WiFi in `config.h`:
   ```cpp
   constexpr char WIFI_SSID[] = "YourWiFiName";
   constexpr char WIFI_PASS[] = "YourWiFiPassword";
   ```
   (there's also an optional static IP in there)
3. open `esp32_robot.ino`, pick your ESP32 board, upload

serial monitor is at 9600 baud.

## part 2: the voice API (`AI/`)

FastAPI + Groq (Whisper large v3) + sounddevice.

1. records 2 s of audio at 16 kHz
2. Groq turns it into text
3. regex pulls out the command and the number
4. sends back JSON for the ESP32

it understands: "forward 10", "backward 5", "left 45", "right 90" (cm and degrees), plus "stop", "scan", "special".

```
"move forward 15 centimeters" → {"distance": 15.0, "rotation": 0.0, "stop": false, "scan": false, "special": false}
"turn left 90 degrees"        → {"distance": 0.0, "rotation": 90.0, "stop": false, "scan": false, "special": false}
"stop the robot"              → {"distance": 0.0, "rotation": 0.0, "stop": true, "scan": false, "special": false}
```

### setup

```bash
pip install fastapi uvicorn groq sounddevice numpy scipy
```

get a Groq API key, then:

```bash
export GROQ_API_KEY=your_key   # never paste it in the code. ask me how i know
cd AI
uvicorn api:app --reload --host 0.0.0.0 --port 8000
```

send a GET to http://localhost:8000/, talk during the 2 seconds, get JSON back.

## when it doesn't work

- **WiFi won't connect**: typo in `config.h`. it's always a typo
- **motors don't move**: check the L298N wiring and the power. then check it again
- **no audio**: mic permissions
- **transcription fails**: Groq key or internet
- **wrong command**: speak clearly, use the format above

## maybe later

sensors (ultrasonic, IR, camera), a servo or gripper, a little screen, a password on the dashboard, a phone app.

made by the VoMo team.

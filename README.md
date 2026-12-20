# Clap-Activated PC Power Switch (ECE 210)
Custom acoustic-sensor circuit (TLC555 timer stage) and Arduino-controlled servo plunger built in 1.5 weeks to trigger PC power/restart actions via sound detection.

### 🎯 Overview & How It Works
* **Acoustic Detection & Timing:** An electret microphone (`MK1`) feeds a **TLC555** timer circuit (`U1`) to condition sound pulses into clean digital triggers.
* **Control Logic:** An Arduino reads the conditioned sensor signal and pushbutton interlock (`switchPin`), counting valid threshold triggers (`checkForKnock`) before actuating the servo (`myServo.write(90)`) to press the physical switch.
* **Source Code:** Full Arduino sketch available in [`clap_switch.ino`](./clap_switch.ino).

### 📐 Schematic & Code Flowchart
![TLC555 and Servo Schematic](Schematic_ece-210Diagram_2026-12-20.png)
![Control Logic Flowchart](Screenshot%202026-12-20%20122604.png)

### 🔧 Engineering Adaptability & Troubleshooting
During the 1.5-week build, two hardware bottlenecks forced rapid field improvisation to hit the deadline:
* **Custom PCB Delay → Breadboard & Perfboard Pivot:** When custom PCB fabrication was delayed, I wired and verified the full TLC555 + Arduino circuit across a breadboard and soldered perfboard.
* **Acoustic Sensitivity Tuning:** When microphone parts were delayed/limited, I coupled a small speaker diaphragm with firm paper to mechanically amplify clap vibrations into a reliable trigger signal.

### 📸 Working Prototype
![Breadboard, Perfboard, and Servo Plunger Prototype](ECE210-image.jpg)

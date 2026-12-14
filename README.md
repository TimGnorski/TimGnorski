# Hi, I'm Tim

Computer engineering student at Marquette University (accelerated B.S./M.S., M.S. in ECE expected Dec 2028). I build embedded systems and robots: sensor hardware, firmware, and the software that makes sense of the data.

## What I'm working on

- **Underground mapping robot** (senior capstone, team lead). An autonomous ground robot that explores and maps GPS-denied mine tunnels, keeps working when the radio drops, and marks people on an operator dashboard. Sponsored by Komatsu's Automation Center of Excellence. On a public 252 m tunnel dataset, LiDAR-only SLAM drifted more than 32 m, so we're fusing wheel odometry, LiDAR, and IMU instead. Code is private under the sponsor agreement.
- **Edge computer vision research** (graduate research assistant, FHWA-funded). Detecting and tracking pedestrians and vehicles at a signalized intersection from a single fisheye camera, running on embedded hardware and reporting only anonymized data. Code is not public.
- **Underwater vehicle** (MESS Lab researcher). Embedded control for thrusters and sensors, leak-detection failsafes, and Arduino test programs for subsystem and full-system testing.
- **Software engineering intern at Komatsu.** Full-stack work on internal mining-technology apps.

## Projects

- **[Uncertainty-aware tunnel exploration](https://github.com/TimGnorski/uncertainty-aware-tunnel-exploration)**: an exploration policy for GPS-denied tunnels that chooses when to close loops to cut map drift. Cuts map error by up to 60% on loop-rich networks for about a third more driving, across 9,000 simulated runs. Graduate algorithms project, with an interactive browser demo.
- **[USB-to-UART converter board](https://github.com/TimGnorski/usb-uart-converter)**: FT232RL board I designed in KiCad, hand-soldered, and verified on an oscilloscope, including catching a reversed LED footprint in my own layout.
- **HazardPod**: a wireless gas and heat sensor pod for underground robots on an STM32 running FreeRTOS, with CO and methane sensors, an 8×8 infrared thermal camera, and Wi-Fi/Bluetooth/USB output. *(Repo coming soon.)*
- **[EmpathySense](https://github.com/TimGnorski/EmotionalDetection)**: a ~$40 TinyML wearable that reads the wearer's stress and the facial expression of the person in front of them, all on an Arduino Nano 33 BLE Sense.
- **[AdaptiveSpeechPerturbation](https://github.com/TimGnorski/AdaptiveSpeechPerturbation)**: summer research (SURF). An adaptive controller using recursive least squares that tunes real-time vowel perturbation for each speaker.
- **[llm-text-to-sql](https://github.com/TimGnorski/llm-text-to-sql)**: fine-tuned T5-small to turn plain-English questions into SQL (team course project).

## Tools I use

C, C++, Python, MATLAB · STM32, FreeRTOS, Arduino · KiCad · ROS 2 · PyTorch, TensorFlow, Edge Impulse · oscilloscopes and the rest of the bench

## Contact

timothy.gnorski@gmail.com · [LinkedIn](https://www.linkedin.com/in/timgnorski)

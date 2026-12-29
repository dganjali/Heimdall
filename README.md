# Heimdall

A prototype for servicing satellites in orbit: predict which one is failing, dock with it, and repair it with a robotic arm. Each part works on its own. They aren't connected into one system.

Built by Daniel Ganjali, Arjan Waraich, Justin Rui and Emerson Ni. It started at NASA Space Apps 2025 under the name JADE and continued at BramHacks 2025.

## Docking simulation

`gazebo_new/` is a Gazebo simulation where a chaser satellite intercepts a drifting dock in zero gravity. The controllers are C++ plugins:

- `thruster_controller.cpp`: PD control with braking as it gets close
- `realistic_orbital_controller.cpp`: adds orbital dynamics (Hill's equations)
- `vision_based_orbital_controller.cpp`: estimates the dock's position with simulated stereo cameras
- `advanced_orbital_controller.cpp`: adds sensor noise and thruster allocation

You need Gazebo (`gz-sim`), Eigen and CMake.

```bash
cd gazebo_new
mkdir -p build && cd build
cmake .. && make
cd ..
./run_simulation.sh
```

## Robotic arm

`robot_arm/` has inverse kinematics, trajectory planning, serial control and Arduino firmware. The keyboard controller shows a live webcam feed:

```bash
cd robot_arm
pip install -r requirements.txt
python arm_control_game.py
```

Upload `arduino/arm_controller_game.ino` to the Arduino first, and set the serial port at the top of `arm_control_game.py`.

`main.py`, the automatic pick-up demo, doesn't run at the moment because its detection module is missing from the repo.

## Models

- **Battery life:** an LSTM with attention combined with XGBoost, trained on NASA's battery aging data. The error averaged about 14 cycles in cross-validation and varied a lot between batteries.
- **Satellite detection:** a YOLOv8 model that finds satellites and debris in images (mAP50 of 0.50 on the validation set).
- **Sensor anomalies:** an early LSTM experiment on SMAP satellite data. It doesn't detect anomalies reliably.

## Dashboard

`dashboard/site/` is a React and Three.js globe with a health panel for two example satellites. The numbers are placeholders.

```bash
cd dashboard/site
npm install
npm run dev
```

## Data

- NASA Prognostics Center of Excellence, Li-ion battery aging datasets
- [Satellites](https://universe.roboflow.com/space-0zlim/satellites-spam6) image dataset from Roboflow (CC BY 4.0)

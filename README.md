#  Tata Nexon EV Modeling 

<div align="center">

![MATLAB](https://img.shields.io/badge/MATLAB-Simulation-orange)
![EV](https://img.shields.io/badge/Electric_Vehicle-System_Modeling-green)
![Battery](https://img.shields.io/badge/Battery-Analysis-blue)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)
![Automotive](https://img.shields.io/badge/Domain-Automotive_Engineering-blueviolet)

### Simulation and Performance Evaluation of Tata Nexon Electric Vehicle

</div>

---

# 📖 Overview

Electric Vehicles (EVs) are transforming the transportation industry through improved energy efficiency and reduced emissions. This project focuses on modeling and analyzing the performance of the Tata Nexon EV, one of India's leading electric vehicles.

The study evaluates battery behavior, power consumption, vehicle dynamics, and driving range under different operating conditions.

---

# 🎯 Project Objectives

✅ Develop a mathematical model of Tata Nexon EV

✅ Analyze battery energy consumption

✅ Estimate vehicle driving range

✅ Evaluate power and torque requirements

✅ Study EV performance under different driving conditions

---

# 🧠 Working Principle

An Electric Vehicle converts electrical energy stored in a battery pack into mechanical energy using an electric motor.

The system consists of:

* Battery Pack
* Battery Management System (BMS)
* Electric Motor
* Power Electronics Controller
* Drivetrain

Energy flows from the battery to the motor, which generates torque to move the vehicle.

Vehicle performance depends on:

* Battery Capacity
* Motor Efficiency
* Vehicle Mass
* Aerodynamic Drag
* Road Conditions

---

# ⚙️ System Architecture

```text
Battery Pack
     │
     ▼
Battery Management System
     │
     ▼
Motor Controller
     │
     ▼
Electric Motor
     │
     ▼
Transmission
     │
     ▼
Vehicle Wheels
     │
     ▼
Vehicle Motion
```

---

# 🚗 Vehicle Parameters

| Parameter        | Value                  |
| ---------------- | ---------------------- |
| Vehicle Model    | Tata Nexon EV          |
| Battery Capacity | 30 kWh                 |
| Motor Type       | Permanent Magnet Motor |
| Peak Power       | 95 kW                  |
| Peak Torque      | 245 Nm                 |
| Vehicle Mass     | ~1400 kg               |
| Drive Type       | Front Wheel Drive      |

---

# 🛠️ Technologies Used

| Technology | Purpose                   |
| ---------- | ------------------------- |
| MATLAB     | Modeling & Simulation     |
| Simulink   | Dynamic System Simulation |
| Excel      | Data Analysis             |
| GitHub     | Version Control           |

---

# 📂 Repository Structure

```text
Tata-Nexon-EV-Model/
│
├── model/
│   ├── ev_model.slx
│   ├── battery_model.m
│
├── results/
│   ├── speed_profile.png
│   ├── soc_curve.png
│   ├── power_consumption.png
│
├── report/
│   └── Project_Report.pdf
│
└── README.md
```

---

# 🔬 Methodology

### Step 1

Define vehicle specifications and battery parameters.

### Step 2

Create battery energy model.

### Step 3

Implement motor and drivetrain model.

### Step 4

Simulate vehicle motion under varying speed conditions.

### Step 5

Calculate:

* Energy Consumption
* Battery State of Charge (SOC)
* Vehicle Range
* Motor Power Requirements

### Step 6

Analyze performance results.

---

# 📊 Sample Performance Metrics

| Parameter          | Simulated Value |
| ------------------ | --------------- |
| Initial SOC        | 100%            |
| Final SOC          | 76%             |
| Distance Covered   | 85 km           |
| Average Speed      | 45 km/h         |
| Energy Consumption | 12.4 kWh/100 km |
| Estimated Range    | 240–300 km      |

*Values shown are for demonstration and simulation purposes.*

---

# 📈 Results & Analysis

## Battery State of Charge (SOC)

The simulation demonstrates gradual battery discharge as vehicle distance increases.

### Key Observations

✔ Stable battery performance

✔ Predictable discharge characteristics

✔ Efficient energy utilization

---

## Energy Consumption

Energy consumption increases with:

* Higher acceleration
* Increased vehicle load
* Aggressive driving conditions

---

## Vehicle Range Estimation

The model successfully predicts driving range based on:

* Battery capacity
* Driving profile
* Motor efficiency

---

# 📸 Output Visualizations

## Battery SOC Curve

```text
100% ┤●
 90% ┤ \
 80% ┤  \
 70% ┤   ●
 60% ┤
     └──────────► Distance
```

*(Replace with actual MATLAB plot)*

---

## Power Consumption

```text
Power (kW)

100 ┤      ●
 80 ┤
 60 ┤   ●
 40 ┤
 20 ┤ ●
    └────────────► Time
```

*(Replace with actual simulation graph)*

---

# 🌍 Applications

* Electric Vehicle Development
* Battery Research
* Automotive Engineering
* Energy Management Systems
* Sustainable Transportation

---

# 🚀 Future Improvements

* Regenerative Braking Model
* Thermal Battery Analysis
* Fast Charging Simulation
* Battery Aging Model
* Real Drive Cycle Simulation
* AI-Based Energy Optimization

---

# 📚 References

1. Tata Nexon EV Technical Specifications
2. Electric Vehicle Technology Explained – James Larminie
3. MATLAB/Simulink EV Modeling Documentation
4. IEEE Papers on Electric Vehicle Energy Management

---

# 🏆 Key Learning Outcomes

* Electric Vehicle Architecture
* Battery Modeling
* Energy Consumption Analysis
* MATLAB/Simulink Simulation
* Automotive System Engineering

---

# 👨‍💻 Author

**Aditya Rathore**

Electronics & Communication Engineering



---

⭐ If you found this project useful, consider starring the repository.

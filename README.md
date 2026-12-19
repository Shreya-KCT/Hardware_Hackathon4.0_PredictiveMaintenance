## Hardware Hackathon 4.0 – Predictive Maintenance System for Industrial Machinery

Team Name: LogicLoop

**1. About Hardware Hackathon 4.0**

Hardware Hackathon 4.0 is a four-day full-stack hardware hackathon focused on developing practical, real-world hardware products.

The hackathon provides an opportunity to transform ideas into functional products through hardware design, PCB development, circuit integration and prototyping.

Participants have access to facilities such as PCB fabrication, 3D printing and other hardware prototyping resources to develop and manufacture their designs.

Our team, LogicLoop, is developing a low-cost retrofit predictive maintenance system for industrial machinery as part of this hackathon.

**2. Project Overview**

Industrial machinery such as CNC machines and PCB manufacturing equipment can experience unexpected breakdowns due to motor degradation, bearing wear, excessive vibration, overheating and other operating abnormalities.

Many existing machines lack built-in condition monitoring systems, making it difficult to identify early signs of machine degradation.

Our project aims to develop a low-cost, ready-to-use predictive maintenance monitoring unit that can be installed on existing industrial machinery to monitor its operating condition.

The system uses multiple sensors integrated with an ESP32 to collect machine operating parameters and provide condition monitoring through a display and monitoring interface.

**3. Problem Statement**

Unexpected industrial machine failures can result in production delays, increased maintenance expenses and reduced operational efficiency.

Traditional maintenance methods often depend on scheduled inspections or repairs after a failure occurs.

There is a need for an affordable and compact monitoring solution that can be retrofitted to existing industrial machinery without requiring significant modifications.

**4. Proposed Solution**

We propose a compact, sensor-based predictive maintenance system designed as a ready-to-use hardware unit.

The system integrates multiple sensing components with an ESP32 microcontroller to monitor important machine operating parameters.

The collected data is used to observe machine behaviour and identify abnormal operating conditions.

The complete electronics are integrated onto a custom-designed PCB, which is housed inside a 3D-printed enclosure.

This enclosure provides a compact and practical form factor, allowing the monitoring unit to be installed on industrial machinery for condition monitoring.

**5. Hardware Components and Their Functions**

ESP32: Main microcontroller responsible for collecting and processing sensor data.

MPU6050: Used to measure acceleration and angular velocity for monitoring machine vibrations and movement.

QMC6309 Magnetometer: Used to measure magnetic field variations.

Temperature Probe: Used to monitor temperature.

Current Sensor: Used to measure electrical current.

OLED Display: Used to display the monitored parameters locally.

Buzzer: Used to provide audible alerts.

Custom PCB: Integrates the electronic components and provides the required circuit connections.

3D-Printed Enclosure: Provides an outer protective housing for the PCB and electronic components, making the system a compact ready-to-use unit.

**6. PCB Design and Development**

The PCB was designed using KiCad to integrate the required electronic components into a compact hardware system.

After completing the PCB design, the design files were submitted for fabrication. The manufactured PCB board was provided to our team.

The electronic components are being soldered and integrated onto the fabricated PCB to develop the complete hardware prototype.

**7. 3D-Printed Enclosure**

A simple outer enclosure was designed for the PCB using 3D printing.

The main objective of the enclosure is to:

- Protect the PCB and electronic components.
- Provide a compact and organized structure.
- Make the monitoring system easy to handle and install.
- Convert the electronic circuit into a ready-to-use hardware unit.

The final design aims to allow the unit to be directly mounted on industrial machinery for monitoring its operating condition.

**8. System Working Principle**

1. Sensors collect machine operating parameters.
2. ESP32 receives and processes the sensor readings.
3. The monitored parameters are displayed on the OLED display.
4. The collected data can be transmitted to a computer for visualization through a monitoring dashboard.
5. The system helps identify abnormal variations in machine operating conditions.
6. The buzzer provides an audible indication when required.

**9. Software and Development Tools**

- Arduino IDE – ESP32 development and programming.
- Visual Studio Code – Dashboard development.
- Python – Data processing and dashboard implementation.
- KiCad – PCB design.
- 3D Printing – Enclosure development.
- GitHub – Project documentation and resource management.

**10. Future Scope**

- Intelligent machine health analysis.
- Improved abnormal-condition detection.
- Early maintenance warning systems.
- Long-term machine performance monitoring.
- Adaptation to different types of industrial machinery.

**11. Team Details**

Team Name: LogicLoop

Team Members:

1. Shraya K
2. Sanjana S
3. Samritha R
4. Monika M

**12. Project Resources**

- PCB Design Files
- CAD Files
- Hardware Prototype Photos
- Project Demonstration Video

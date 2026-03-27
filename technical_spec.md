1. Technical Specification: Hardware-Aware Perception Systems
Focus: Bridging Multilayer PCB Design with Computer Vision Pipelines

1. Embedded Systems Foundation (Park Controls Internship)
During my tenure as an Embedded Design Engineer, I specialized in the development of high-speed Data Acquisition (DAQ) systems. This experience provided a deep understanding of the physical layer where robotics perception begins.

Multilayer PCB Design: Engineered 4-layer and 6-layer boards focused on maintaining high signal integrity for sensitive sensor data.

Signal Integrity & Noise Mitigation: Implemented rigorous routing techniques to minimize crosstalk and impedance mismatches, ensuring that the raw data fed into downstream AI models is free from hardware-induced artifacts.

EMI/EMC Compliance: Optimized component placement and ground planes to shield perception sensors from high-current motor noise—a critical requirement for collaborative robots (AMRs).


2. The Hardware-Software Bridge for Robotics
Most Computer Vision models fail in production because they ignore the underlying hardware constraints. My approach integrates:

A. Sensor Reliability & Signal-to-Noise Ratio (SNR)
In a robotics context (like Peer’s AMRs), sensor data (LiDAR, Depth Cameras) is often degraded by electrical interference.

Hardware insight: I understand how power fluctuations and EMI affect the reliability of frame rates and depth accuracy.

Software implementation: I build CV pipelines with adaptive filtering to handle "noisy" real-world inputs from physical sensors.

B. Edge Compute Optimization (NVIDIA Jetson / Edge Devices)
Robotic "intelligence" is limited by the power and thermal envelopes of the onboard hardware.

Optimization: My background in embedded systems allows me to profile perception code not just for accuracy, but for Memory Footprint and Inference Latency.

Constraint-Aware Design: I focus on quantization and pruning techniques to ensure YOLO-based models run at consistent frame rates on limited compute modules.


3. Why This Matters for SLAM & Perception
Simultaneous Localization and Mapping (SLAM) is a "Hardware + Math" problem.

IMU/Odometer Fusion: Understanding the electrical latency between a wheel encoder and the processor allows for more accurate sensor fusion.

Ruggedized AI: My goal is to develop perception stacks that are as robust as the PCBs they run on, ensuring that collaborative robots can operate safely in unpredictable industrial environments.

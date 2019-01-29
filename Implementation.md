## Hardware
### Sensors 
1.  **Pressure sensors:** A total of four Force-Sensing Resistors (FSR) to be integrated with commercially available insoles, in order to determine the GRFs during the gait cycle and training. For each insole, one sensor would be located at the regions corresponding to the heel and the tip of the foot. FSR were used due to their size, which enables ease of integration with the insoles, low cost, and good shock resistance.

2. **Inertial Measurement Units (IMU):** Six IMUs for calculation of the ankle and knee joint angles. On each side, the IMUs are to be located on the upper and lower leg segments and on the foot. 
### Actuators
1. **Vibration actuators:** 2 Linear Resonant Actuators (LRA), one for each side. These are to be integrated with the prototype shoe to provide tactile biofeedback to the patient upon detection of any gait abnormality. LRAs constitute a viable alternative to the more expensive piezoelectric haptic actuators. 

2. **Speaker:** A piezo speaker to provide auditory feedback is mounted on a belt on the waist of the patient. This will inform the user of any irregularity that may be detected in his walking. Furthermore, during training, it will provide the patient with a description of each task, alongside real-time feedback on his performance. The volume is adjustable through a knob on the Raspberry Pi.

### Mechanical design 
1. **Prototype shoe:** Commercially available shoes customised to allow integration of the pressure sensors and of the vibration actuators on the plantar aspect of each foot.
2. **Wearable bands:** Elastic bands featuring rigid slots for the IMUs. These are to be worn at the lower calf and thigh to minimise any undesirable variation in the position and orientation of the IMUs. 
3.  **Wereable belt:** A stretchable belt to house the Raspberry Pi for real-time data acquisition and processing, the speaker for auditory feedback, and the battery for power supply.

Connectors between the prototype shoes, the joint bands, and the belt will ensure the communication among the different hardware components, alongside comfort to patients of different anatomical sizes, and portability.




 



## Hardware
### Sensors 
1.  **Pressure sensors:** A total of four Force-Sensing Resistors (FSR) will be integrated with commercially available insoles. These FSR's will be used to determine the ground reaction force's (GRF) during the gait analysis and training. For each insole, one sensor is located at the heel and another is at the foot. Force-Sensing Resistors were used due to their size, which enables ease of integration with the insoles, low cost, and good shock resistance.

2. **Inertial Measurement Units (IMU):** Three IMU's are to be used to calculate of the ankle and knee joint angles. The IMUs will be located on the upper and lower leg segments and on the foot. 
### Actuators
1. **Vibration actuators:** A Linear Resonant Actuator (LRA), will be integrated with each prototype shoe to provide tactile biofeedback to the patient upon detection of any gait abnormality. LRAs constitute a viable alternative to the more expensive piezoelectric haptic actuators. 

2. **Speaker:** A piezo speaker will provide auditory feedback, mounted on a belt worn by the patient. This will inform the user of any irregularity that may be detected in his walking. Furthermore, during training, it will provide the patient with a description of each task, alongside real-time feedback on his performance.

### Mechanical design 
1. **Prototype shoe:** Commercially available shoes customised to allow integration of the pressure sensors and the vibration actuators on the plantar aspect of each foot.
2. **Wearable bands:** Elastic bands featuring rigid slots for the IMUs. These are to be worn at the lower calf and thigh to minimise any undesirable variation in the position and orientation of the IMUs. 
3.  **Wearable belt:** A stretchable belt to house the Raspberry Pi for real-time data acquisition and processing, the speaker for auditory feedback, and the battery for power supply.

Connectors between the prototype shoes, the joint bands, and the belt will ensure the communication among the different hardware components, alongside comfort to patients of different anatomical sizes, and portability.

## **Software**
The primary goal of the software in this system is to capture the data from the sensors worn by the user, process this data and then provide feedback based on their gait characteristics. There will be two modes of operation for the software, “Training” and “Gait Analysis”. In training mode the user will perform rehabilitation exercises, the software will track their performance and provide feedback. In Gait Analysis mode the software will monitor the characteristics of the users gait, alerting them if their walking differs from that of a healthy patient.

### **Data Acquisition:**
The movement of the patient will be recorded by polling each of the sensors mentioned. Separate threads will handle the data from the pressure sensors and IMU’s. Whenever data from one of these sensors is available the appropriate thread will woken up and the data will be read in for processing.

### **Data Processing:**
The data collected from the sensors will be used to detect when the characteristics of the users gait differs from those of a healthy person’s gait. 

Once again separate threads will be used to process the data from the pressure sensors and IMU’s. When in “Gait” mode, deviation from a healthy gait detected by either of the sensors will result in feedback (audio or vibration) being sent to the user to alert them to this deviation. In “Training” mode the aim is not to detect deviations from a healthy gait but rather to provide the user with feedback on their performance in a variety of training exercises. This feedback will be communicated through a GUI also running on the Raspberry Pi.

### I/O
User interaction with the software will take place primarily through use of a GUI. From the GUI the user will be able to receive feedback on their gait characteristics, their performance in training exercises and switch between gait and training modes.

Additional feedback will be provided to the user in the form of audio from a loudspeaker and vibrations from actuators within the shoes.




 



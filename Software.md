The primary goal of the software of the GAIT system is to acquire, process, and analyse data from the sensors worn by the patient to provide feedback based on their gait characteristics and exercise performance.

## Modes of operation and approaches
Two are the modes of operation for the software, namely Gait and Training mode. In Gait mode, the characteristics of the patient's walking are detected, with auditory feedback being provided upon detection of any irregularities. Data is classified by means of a convolutional neural network (CNN) into three classes, namely healthy, hemiplegic, and foot drop gaits. A four-layered CNN was extensively trained using 4 healthy subjects, who were required to walk at slow, average, and fast pace for several minutes, and through simulations of the hemiplegic and foot drop gaits. Acceleration and gyro data from the 3 IMUs mounted on the affected limb, and from the pressure sensors embedded in both insoles were fed in the CNN for this purpose. In order to train the CNN, data was processed offline, using a bandpass filter, followed by appropriate chunking and resampling.

Training mode offers typical game-based rehabilitation exercises, including weight shifting and calf pushes, which are streamed to an external device. During weight shifting, the user is required to move his/her weight from one foot to the other to reach the force targets set in two display bars, corresponding to fractions of the body weight, which was pre-recorded during calibration. Similarly, targets are set in the calf pushes exercises, whereby the user is to shift his/her weight from heel to toes. In this exercise, targets are displayed in the form of concentric rings.

## General Architecture

### Data Acquisition
Movement is recorded by polling each of the aforementioned sensors, with separate threads handling the data from the FSRs and IMUs. When data becomes available from one of these sensors, the relative thread will be activated and the data will be read in for processing.

### Data Processing
Separate threads are used to process the data from the pressure sensors and IMUs. In Gait mode, irregularities in the gait detected by either of the sensors will result in audio and vibrotactile feedback being sent to the user. In Training mode, feedback on the user's performance will be communicated through a GUI running on the Raspberry Pi.

### I/O
User interaction with the software takes place primarily through use of a GUI. From the GUI, the user is able to receive feedback on their gait characteristics and performance during training, as well as to switch between the two modes offered by this device.

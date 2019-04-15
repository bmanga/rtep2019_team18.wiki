A four-layer Convolutional Neural Network (CNN) was used to classify walking by the gait nature, shown in the figure below. This was done using 20 data series: 6 for each of the IMUs, and 1 for each foot from the combination of the FSRs embedded in the toe and heel regions. 

<p align="center">
	<img ! src = https://user-images.githubusercontent.com/46964367/56130208-30c04080-5f7c-11e9-870f-df42b516ba11.png width="700" >
</p>


## Signal Processing for CNN training
### Filtering, Chunking, Resampling
An FFT is calculated using the data from the FSR mounted at the heel of one foot stored in a circular buffer to calculate the dominant frequency of the gait. This is done periodically on a separate thread. A 5<sup>th</sup>-order butterworth bandpass filter is then applied to the data every second around the obtained frequency.

Each signal is then chunked into gait cycles using peak analysis, and the last cycle is obtained. This is finally resampled to 20 data points. In short, this algorithm aims to replicate in real-time the offline processing employed to train the CNN.

## Communication architecture
A streamer executable gathers data from all sensors and acts as a websockets server, sending the data over a specific port (9004). Other executables act as clients that connect to the server. This allows communication both through the internet on different machines and both locally on the Raspberry Pi. These executables include StreamReader, QtSensorsDisplay, and GaitAnalysis.

Click [here](https://github.com/bmanga/rtep2019_team18/wiki/Software) to go back to the Software section of the Wiki.
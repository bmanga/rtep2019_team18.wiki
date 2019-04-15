A Convolutional Neural Network (CNN) was used to classify walking by the gait nature, shown in the figure below. This was done using 20 data series: 6 for each of the IMUs, and 1 for each foot from the combination of the FSRs embedded in the toe and heel regions. 

<p align="center">
	<img ! src = https://user-images.githubusercontent.com/46964367/56130208-30c04080-5f7c-11e9-870f-df42b516ba11.png width="700" >
</p>


## Signal Processing for CNN training
### Filtering, Chunking, Resampling
PRIMA FFT PERIODICALLY = 5S
THEN
Each raw data series was filtered using a 5<sup>th</sup>-order Butterworth bandpass filter around the dominant frequency. PERIODICALLY ON A DIFFERENT THREAD.
AT THE SAME TIME - TAKE DOMINANT FREQUENCY AND APPLY BANDPASS
Each signal was then chunked into gait cycles using peak analysis, and finally resampled to 20 data points.

## Communication architecture
1. Streamer executable gathers data from all sensors and acts as a websockets server streaming the data over a specific port (9004)
2. Other executables act as clients that connect to the server. This allows communication both through the internet on different machines and both locally on the Raspberry Pi. These executables include StreamReader, QtSensorsDisplay, and GaitAnalysis.

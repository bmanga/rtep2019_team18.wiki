A Convolutional Neural Network (CNN) was used to classify walking by the gait nature, shown in the figure below. This was done using 20 data series: 6 for each of the IMUs, and 1 for each foot from the combination of the FSRs embedded in the toe and heel regions. 

## Signal Processing for CNN training
### Filtering, Chunking, Resampling
Each raw data series was filtered using a 5<sup>th</sup>-order Butterworth bandpass filter around the dominant frequency. Each signal was then chunked into gait cycles using peak analysis, and finally resampled to 20 data points.

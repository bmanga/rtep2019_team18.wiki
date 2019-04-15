## Requirements

In order to provide effective real-time visual, vibrotactile, and auditory feedback to the user, this device requires minimum delays in data acquisition, processing, and analysis. Real-time requirements differ between the two modalities.

### Gait Mode
In the healthy walk, a complete gait cycle lasts approximately 1.05s, with 60.4% corresponding to the stance phase, and the remaining 39.6% to swing. In stroke survivors, this increases to approximately 1.32s, with the swing phase taking up 40.5% of the entire gait cycle [1]. Therefore, to capture the gait kinematics and provide feedback before a successive walking cycle is completed, in gait mode, delay should never exceed 2.64 ± 0.2 s, this corresponding to the gait cycle duration of average-paced hemiplegic walking. 

### Training Mode
In addition to auditory assistance, training mode provides visual feedback through the GUI displaying interactive games. In this context, a response time of 100 ms is perceived as instantaneous by the user [2], and it is therefore considered the real-time requirement to be met during this mode.

## Evaluation

**1. Sampling rate**

A sampling rate of 20Hz was set for both the IMU and FSR sensors. This was appropriate to meet the real-time requirements, whilst maximising computational efficiency.

**2. Buffering size**

For Gait mode, a circular buffer of 256 entries was used. This allows storage of data over a total of 12 seconds, therefore reliable computation of the Fast Fourier Transform (FFT) for real-time processing of the data series. No buffer was employed for Training mode.

**3. How does the buffering impact on real-time performance and how much latency is introduced?**

The use of a circular buffer does not introduce delay to the real-time system. In Gait mode, latency arises from the data-analysis algorithm evaluation frequency of 1Hz. This corresponds to a delay of 1s, which is subjected to increase by up to 1 gait cycle, depending on the timing of the new incoming signal. Therefore, feedback on the nature of the gait will be provided with a latency of 1 to 2.32 seconds from occurrence of any gait abnormalities. This meets the aforementioned requirement of 2.64 second.

In Training mode, delay will depend upon the network, with a latency of 0.05 ms if the application runs locally. Testing resulted in a delay of up to 10 ms, when connected to an external network. The real-time requirement of 100 ms is therefore met during Training mode.

**4. Channels and bus protocol?

*What bus protocol should be used (I2C, SPI, ...) and why?

*Low-level implementation: kernel or userspace and why?

*Data flow from hardware to GUI to output with data formats, latencies, processing and conversions.

*How many threads are needed and/or how can the load be distributed to allow a responsive application?

*How to implement the GUI? Permitted refresh rate and latency resulted from it.

##### References
1. J. Boudarham et al. "Variations in Kinematics during Clinical Gait Analysis in Stroke Patients," PlosUne, vol. 8, no. 6, pp. e66421, 2013
2. R. B. Miller. "Response time in man-computer conversational transactions," Proceeding AFIPS '68 (Fall, part I), pp. 267-277, 1968.
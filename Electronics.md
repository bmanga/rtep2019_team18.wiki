Two custom Printed Circuit Boards (PCB) were designed and manufactured for this system. One to house the MPU6050 IMU and one to facilitate the connection of both the FSR's and IMU's to the Raspberry Pi.

<p align="center">
<img width="480" alt="PCBs" src="https://user-images.githubusercontent.com/16757699/56078480-70522580-5de0-11e9-99be-4acdaa999f1b.PNG">
</p>


## IMU Board
The PCB designed for the IMU allows the MPU6050 QFN package to be mounted along with the appropriate passive components which are configured according to the typical operating circuit as shown in the datasheet. Additionally 4.7kOhm pull up resistors are included on the SCL and SDA I2C lines.

<p align="center">
<img width="370" alt="RPI HAT" src="https://user-images.githubusercontent.com/16757699/56078481-747e4300-5de0-11e9-9b86-c8d428d0ca3c.PNG">
</p>




## Raspberry Pi HAT
The second board designed allows for the sensors to be connected to the appropriate pins on the Raspberry Pi. This board sits on top of the Raspberry Pi and plugs in to the 40 pin header. The functions of this board include:

1. **IMU Pin Headers:** Pin headers are included to allow for each of the 3 IMU's to be connected to the Raspberry Pi enabling data to be collected.
2. **FSR Pin Headers:** Additional Pin headers allowing the FSR's to be connected to the voltage divider circuit and MCP3008 ADC.
3. **MCP3008 ADC:** The 8 Channel ADC is housed on the Raspberry Pi HAT and allows the analogue signal from the FSR's collected and converted into a digital signal which is read in to the Raspberry Pi.
4. **Power Indicator:** A power LED is included on the board to indicate when the Raspberry Pi HAT and sensors are powered.

<p align="center">
<img width="313" alt="IMU PCB" src="https://user-images.githubusercontent.com/16757699/56078484-76e09d00-5de0-11e9-9186-d2fba0903467.PNG">
</p>

All the board schematics can be found [here](https://github.com/bmanga/rtep2019_team18/tree/master/hardware/Electronics).

Click [here](https://github.com/bmanga/rtep2019_team18/wiki/Hardware) to go back to the Hardware section of the Wiki.
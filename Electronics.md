Two custom Printed Circuit Boards (PCB) were designed and manufactured for this system. One to house the MPU6050 IMU and one to facilitate the connection of both the FSR's and IMU's to the Raspberry Pi.

## IMU
The PCB designed for the IMU allows the MPU6050 QFN package to be mounted along with the appropriate passive components which are configured according to the typical operating circuit as shown in the datasheet. Additionally 4.7kOhm pull up resistors are included on the SCL and SDA I2C lines.
1.0 Background

The OpenIMU300 family supports an open source software stack for developing custom IMU algorithm applications.  There are three core **Reference** applications _**IMU**_, _**VG_AHRS**_, and _**INS**_.  The OpenIMU300ZI and OpenIMU300RI ship with the IMU application installed.  The VG_AHRS application provides an independent dynamic attitude and heading algorithm.  The INS application interfaces to an external GPS with NMEA messages and provides a loosely coupled GNSS/INS Kalman filter.  

There are also **Educational** applications used for learning the OpenIMU platform.  These are _**Leveler**_, _**Compass**_, and _**GPS_Test**_.  The Leveler application uses the accelerometers to compute a static roll and pitch solution.  The Compass application uses the magnetometer to compute heading and demonstrates the procedure of Hard and Soft Iron Calibration.   The GPS Test application reads GPS Data on one port, formats into **standard** packets and outputs the data on the primary port. 

OpenIMU300 family consists of OpenIMU300ZI and OpenIMU300RI modules.  Both of these modules have ST Micro M4 CPU, and 9-axis IMU (3-Axis Accelerometer, 3-Axis Gyro, and 3-Axis Magnetometer).  The OpenIMU300ZI has two UART ports and one SPI port.  The OpenIMU300RI has one CAN port and one RS-232 port.

2.0 Detailed Specifications:

3.0 Test Requirements:

4.0 Test Results:
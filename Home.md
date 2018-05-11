
# Introduction to Quadcopter Project
In the past several years, drones have transformed from high-end professional photography tools to enthusiast’s digital products. Drones have stepped down from the altar and are getting closer to people's lives. When people talk about drones, it usually has a high-tech and high-level feeling. It seems unimaginable to make a drone for those people have never touched this part. In fact, the structure of a basic drone is not complicated at all, with several major components and combined correctly, everyone can DIY their own drone, as long as they are willing to move hands. Four-motor drones are the most popular kind that people would like to use. Because if parts are broken during the test, it can be simply replaced by a new one. Below, We will introduce the basic principle of how a drone moves, how to control it with a self-balancing system, and what components are need for a quadcopter. Also based on our own experience and research, We will give some of our ideas and technical support.

# Setup
* MPU9250
* Readytosky 250 FPV Racing Drone Frame
* TATTU 1300mAh 4s 75c Lipo Battery
* FlySky i6 FS-i6 2.4G 6CH AFHDS RC Transmitter and Receiver
* FVT LittleBee 20A-S ESC
* DL2205 2300KV brushless motor
* Two-Blades 6045 props
* Arduino Uno R3

# Features
* Auto-leveling: Using PID controller to generate an ESC output for angle correction. MPU is used to read the current angle
* 8 DOF: Roll turning, pitch turning, yaw turning and up & down
* Interrupts: PCINT subroutine to read the RF transmitter signal
* 222hz Refresh rate: The ESCs output are updated 222 times per second as well as the MPU sampling frequency.
* Powerful: Four 2300 kV motor with 6045 props give max throttle of 1.6kg. The weight of the quad is around 500g. From Newton’s second law, the instantaneous acceleration at max power is 21.56 m/s^2

# MPU 9250(IMU)
An inertial measurement unit (IMU) is an electronic device that measures and reports a body's specific force, angular rate, and sometimes the magnetic field surrounding the body, using a combination of accelerometers and gyroscopes, sometimes also magnetometers. (PPT) IMU 9250 is a chip that including gyro, accelerometer and magnetometer. All of these working together will help the drone known it’s angular offset, with the PID control, it can implement self-balancer. Also, the angle would help the drone complete roll turning, pitch turning and yaw turning.

![](https://github.com/fischejh/ECE387_Mid/blob/master/imu_setup.png?raw=true)

## Register 107(Power Management 1):
![](https://github.com/fischejh/ECE387_Mid/blob/master/clksel.png?raw=true)
## Accelerometer & Gyro full scale set, Register 28(hex. 0x1C)  & 28(hex. 0x1B)
![](https://github.com/fischejh/ECE387_Mid/blob/master/accel_fs_sel.png?raw=true)
![](https://github.com/fischejh/ECE387_Mid/blob/master/gyro_fs_sel.png?raw=true)

## Reading Data
Method:
![](https://github.com/fischejh/ECE387_Mid/blob/master/writeMPU.png?raw=true)
Register Map:
![](https://github.com/fischejh/ECE387_Mid/blob/master/address.png?raw=true)
Bitwise operation: 
              00000000 | 00010110 = 00010110

## MPU Output Algorithm:
![](https://github.com/fischejh/ECE387_Mid/blob/master/innerClock.png?raw=true)
1. inner Clock and while() make sure the program will wait until reaching 4500 microseconds
2. Subtract Raw data from Offset Calibration result
3. Gyro: convert rotational speed to angle, 1/65.5/222.2 gives us 0.0000687 as output
4. Gyro: compensate the drift in roll / pitch turning. The graph has shown it’s a sine wave.
5. Acc: asin(vector_dir / vector_total) gives us the current angle
6. Integrate gyro and acc:
	a. gyro is sensitive to drift, causing by the loop 
	delay
	b. acc is sensitive to small vibration. 

#ESC
## Initialization
![](https://github.com/fischejh/ECE387_Mid/blob/master/escSetup.png?raw=true)
* Port Manipulation
 	Fast digitalRead() & digitalWrite()
* Pulse Width between 1000 microseconds and 2000 microseconds indicating min and max throttle
![](https://github.com/fischejh/ECE387_Mid/blob/master/esc_setup.png?raw=true)
## BLHeli_Suite
![](https://lh3.googleusercontent.com/ufa0wILZWgLazQa1brfO2V5CD9DzvOOzw0Kl8mGZrvtTVgvqzmvkGu7sLZKL29w4dhwbotkeYohgnUTNPR0bDoWvKEjQIofVAK7z5lT9NGzSdp6SLktO1aU6ROG8kVXo4faSrtHFR3EE2EyqK_AcoLuprGrAergMdU_1LcIy1cg3BfiH531fMzwrYGtV6x_REyuWoa01GgP1RFWp__EespTgy7XZw5Y17IkI0JiPP4x2H5IV5VdFiHkjtttahgiwBiHB-KfEADZGTUhqWH2CWdU3SZseqG6CaqFTjOPui90XjH3njSYv8tOW_0UHMgu6OiDidteu5Xm2a29mj3243E6pecfP1sKGJlfoxGrqn9dw5RJl6c-PfGL9HtZcsAwIb1rnGIhDVBAS2ZhtH2LgsJtZbORcPXf9_gHKhnwHbbETVGNLhABngu3lcKu6eSABRuSbDWQHVBH_XgkIeX4JCTPnBcH99VXl6UmlBOBNWZC2ozGOUufz87jtA4TNHghxD7h9-hHeXANFC2LmV1ulHe9SA0ebOj7ofhlmXD01BBRJr7ro1GM8HpnFxegvYLPuhsV2ZyRIG0wigeVuiNVrpcHWHlfYLK59U_N-Ljb3XfkJriYJUrIIdZbJFO1BiW5fpwdq0ycnpRPbcaVOIEkZ-SestT4UlOfw=w1139-h747-no)

# Transmitter & Pin Change Interrupt
## Reason to use Interrupt
pulseIn() function causes 10000 microseconds delay. This will cause the flight to be unstable
![](https://github.com/fischejh/ECE387_Mid/blob/master/intrpt.png?raw=true)
1. Enable PCINT, A0-A4 is PCIE1
2. Set masking register to each pin
![](https://github.com/fischejh/ECE387_Mid/blob/master/pcicr.png?raw=true)

# PID(Proportional, Integral, Derivative)
* P controller output is linear to error, it plays the most significant role in turning. However, will cause overshoot problem.

* D controller algorithm will sense the difference between last stage and current stage error; the output is generated as a resistive force to the angular motion. It reduces the overshoot effect of P controller

* I controller will sum all the errors in each stage thus the output has the pattern of low frequency, high amplitude damped motion. It is commonly used to solve the angle drifting caused by wind, which is known as the static state error

## Stage 1:
![](https://github.com/fischejh/ECE387_Mid/blob/master/error.png?raw=true)
## Stage 2: 
![](https://github.com/fischejh/ECE387_Mid/blob/master/gain.png?raw=true)
![](https://github.com/fischejh/ECE387_Mid/blob/master/PID_i.png?raw=true)
![](https://github.com/fischejh/ECE387_Mid/blob/master/PID_d.png?raw=true)
## Stage 3: 
![](https://github.com/fischejh/ECE387_Mid/blob/master/adding.png?raw=true)

# PID Tuning
* What does it mean by tuning? ->  Tuning PID gains
* Here are some tips learned from crashes….
Start with D in step of 5, you definitely want the lock in feeling;
    increase the D gain until the motor causes fast vibrations
Increase P gain in step of 0.1, until it causes overshoot
Increase I gain in step of 0.02, you will notice the quad becomes more and more stable
Step size & final turning varies from diff. builds
![](https://github.com/fischejh/ECE387_Mid/blob/master/gainval.png?raw=true)

# 6 DOF turning
![](https://github.com/fischejh/ECE387_Mid/blob/master/spring_2017_sketches_key5.jpg?raw=true)
Concept of the Net Force, just simply add them up
![](https://github.com/fischejh/ECE387_Mid/blob/master/esc_speed.png?raw=true)
When turn to right, error is positive, thus the output is positive. We want Motor 1 & 2 to slow down, and increase speed of  3 & 4. Same idea for pitch and yaw.
![](https://github.com/fischejh/ECE387_Mid/blob/master/spring_2017_sketches_key4.jpg?raw=true)
1. Motor 1 & 3 CW, 2&4 CCW.
2. The direction of the prop is always the thick side facing the rotating direction

# Wiring
1. MPU9250:
	3.3V, GND, SCL,SDA
2. RF receiver:
	5V, GND, chanel1-4    	TO A0-A3
3. ESCs
	a. signal cables to 		PIN 	8-11.

	b. GND to GND

	c. Power cables: 	soldered together 	with heat shrink  to 	LIPO battery
	

![](https://github.com/fischejh/ECE387_Mid/blob/master/wiring.jpg?raw=true)
![](https://lh3.googleusercontent.com/G_LG_gVwtlmDA_YFmSORHDpCxFmj7QtKyx18dadfSpOab73iyA3AXKoDgS719RGOVEhkbYYThUsTSycJ35ClZ4e1dL0nyyVj7QtosnY6yLMfmR2E-AkkFMppBq5ztEqYgla4Fyawd2cE2lpu9w5Qzfhg8sf7n6pvE873gaFU2e-mS0TL2cfvXdltmbUcbUoISomWOZ61Y_qEnk_P_9xPZBs1PC3AOZDInP8WMEgv1SPiW7cDc5rVxb8t8S2Z-jpptAKhBk0eStrWBlk89ZqkY4gB6NgjNQtTQFS3G7Yk8aJmyLfAVBxONc_N9laaMFweWg9wSRDJHr2bnSkeARvfCggjLxmAP_EdizA6YVKIBdAfcK5LX2WhaEisuX7SSMjP7r9Mu4AfD63dT8yXcKS4M73BbQdGxZBqnL6kmo0_zhO3WqEoU9NN1AChQ0uRNZuO9HgJasSoZ9EP30ndIZ0CiWjExkgxwANF_3FE-4WP1D0XT7yX0pm0nkQvfNLAl25OjzGEz48lovF80bnXllVXZVD8k8Q7TRPiLvxbuPCplnjepJB-nebtztq7nNqasheq1gczqunyFABMICMlC9ktsjMg1djS5roKmxIgn05oxVVf9_V_EyNd1MkokwFCYOHyYhm9MIpPhcYMXtA5ixaY2-a-rR2y3TUJ=w683-h910-no)
![](https://lh3.googleusercontent.com/bPZkVOI1e9FzUxqtgXtpII9vdmi3YH1BywzKhXepEMtpxIDmMfTKPjECjzbqVk7hxZZ-atRgQ6OTvFusXA9K4mHIxZmQ-Co45-9ZhEoKFufFlJOtlyGkDx9uk74Ba5icP0X9jx7Ds1AjnfOmrAQnfQ7Tfn0DKQ4EbDpIms2IYXMi5489BA59qar9lykks6toyj5Tn53sv9LQ3jSO5t1j5ZP-J5lqORQGKSj020u87yvfJMqXTYM7T6oTEdBckFccD_DTPHdSB_sfH9sr1_19Ny8s60tAyLACUpkYNp-3W2p38FdGaTYmlqyVv-q5z3Uq967wYAtyCivaFLndVnym2mtJGHqhiOsBZDNmIQ_1eo61n0pPCtD-legZ5H_HXfQfQrekKvTYtqBbTA6p9mjOcSmfJ0zM3H-Oim1Eh-yZafY_kJky9P07f5VO1NBTZY6FzCDMc0WXk5cRVycNKyvOVa8LlR5tuAN-HaFy97ZPx1uV5-obxu1m6zl27OXc2MLeBu1wfSw3YrYE5wcntUFaZRSJrlKsfS-kkULj5kGYItPcrkh4eLei2somWmkVWYwNzCNwPRS2u_Zqtwb4H8PEXVz3kP90vspP6iMyaBaRBpJUblztLvQrjAiu2WcQCifoTFsXMwyUW4viPtqf3_rF9TL-4vEZioHS=w683-h910-no)

# References
* Joop Brokking’s Youtude chanel
https://www.youtube.com/user/MacPuffdog
* MPU-9250 Register Map and Descriptions



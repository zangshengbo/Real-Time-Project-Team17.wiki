# Welcome to the Real-Time-Project-Team17 wiki!
## Hardware Device Design

In this assignment we used a ultrasonic distance sensors and its called HC-SR04, which has the main technical parameters:

Module main technical parameters:
1.Working Voltage : 5V(DC)

2.Static current: Less than 2mA.

3.Output signal: Electric frequency signal, high level 5V, low level 0V.

4.Sensor angle: Not more than 15 degrees.

5.Detection distance: 2cm-450cm.

6.High precision: Up to 0.3cm

7.Input trigger signal: 10us TTL impulse

8.Echo signal : output TTL PWL signal

Mode of connection:
1.VCC
2.trig(T)
3.echo(R)
4.GND

In a normal ultrasonic distance sensors,the sound is composed of oscillating waves passing through a medium (eg, air), defined by the proximity of these steps, defined as frequency. Only a few sound waves (audio range) can be heard, and a very low sound defined As a "sound" range is defined as a "infrasound" with a high frequency sound called "ultrasonic". Ultrasonic sensors are designed to use radar-based ultrasonic reflections to sense object proximity or distance ranges to calculate the time required to reflect A sensor and a solid object. Ultrasonic is mainly used for human ear stealth, best accurate in the short distance.

The ultrasonic sensor consists of one or more ultrasonic transmitters (essentially a loudspeaker), a receiver and a control circuit. The transmitter emits high frequency ultrasound and ejects any nearby solid objects. Some of the ultrasonic noise is reflected and detected by the receiver on the sensor. The return signal is then processed by the control circuit to calculate the time difference between the transmitted and received signals. Finally, we can use come math to calculate the distance between the sensor and the reflective object. 

In HC-SR04, there are only one ultrasonic transmitter and one receiver, and the circuit of the HC-SR04 as is shown below:

![my](https://scontent.flcy1-1.fna.fbcdn.net/v/t31.0-8/17991286_446410359042660_6579415606591526153_o.jpg?oh=42acd3a1fe4d8e30b1ebf4241d6af431&oe=598B55AC)

In this circuit, 



![connect](https://scontent.flcy1-1.fna.fbcdn.net/v/t31.0-8/17917422_446410355709327_3178558124572420_o.jpg?oh=dd703462ab18cf81273cbe2433293dff&oe=597DB8CE)




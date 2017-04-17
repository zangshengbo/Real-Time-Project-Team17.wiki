# Welcome to the Real-Time-Project-Team17 wiki!
## Hardware Device Design

### HC-SR04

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

![my](https://scontent.flcy1-1.fna.fbcdn.net/v/t1.0-9/17990866_446415419042154_275353289929159180_n.jpg?oh=2ca3c29cd1e476a9297ea6a08c3aa574&oe=597E9884)

Mode of connection:
1.VCC
2.trig(T)
3.echo(R)
4.GND

In a normal ultrasonic distance sensors,the sound is composed of oscillating waves passing through a medium (eg, air), defined by the proximity of these steps, defined as frequency. Only a few sound waves (audio range) can be heard, and a very low sound defined As a "sound" range is defined as a "infrasound" with a high frequency sound called "ultrasonic". Ultrasonic sensors are designed to use radar-based ultrasonic reflections to sense object proximity or distance ranges to calculate the time required to reflect A sensor and a solid object. Ultrasonic is mainly used for human ear stealth, best accurate in the short distance.

![my](https://scontent.flcy1-1.fna.fbcdn.net/v/t1.0-9/17884093_446419905708372_3572735868597878373_n.jpg?oh=01bab35656c336074e27c7b538c59bd2&oe=594DA51E)

The ultrasonic sensor consists of one or more ultrasonic transmitters (essentially a loudspeaker), a receiver and a control circuit. The transmitter emits high frequency ultrasound and ejects any nearby solid objects. Some of the ultrasonic noise is reflected and detected by the receiver on the sensor. The return signal is then processed by the control circuit to calculate the time difference between the transmitted and received signals. Finally, we can use come math to calculate the distance between the sensor and the reflective object. 
In HC-SR04, there are only one ultrasonic transmitter and one receiver, and the circuit of the HC-SR04 as is shown below:

![my](https://scontent.flcy1-1.fna.fbcdn.net/v/t31.0-8/17991286_446410359042660_6579415606591526153_o.jpg?oh=42acd3a1fe4d8e30b1ebf4241d6af431&oe=598B55AC)

When we build circuit and connect the device with raspberry pi, the sensor output signal (ECHO) is rated at 5V but the GPIO pin on the Raspberry is rated at 3.3V, which means when we sending a 5V signal into the GPIO pins the Raspberry Pi board may be damaged, so we need to use a voltage divider circuit to fix this problem. In this circuit, we need to use resistor circuit consisting of two resistors to reduce the sensor output voltage to 3.3v to allow Raspberry Pi to running. 
The voltage divider circuit consists of two resistors (R1 and R2) connected in series to the input voltage (Vin) and need to be reduced to our output voltage (Vout). Vin is the ECHO and it need to be reduced from 5V to 3.3V as the Vout.
So that we could do the math calculate:

![my](https://scontent-lht6-1.xx.fbcdn.net/v/t1.0-9/17990705_446497825700580_3697498295315761784_n.jpg?oh=052e91cc6fff0b4c7e4ded3fe44c9d5d&oe=599A6982)

Our input voltage (5V) and our required output voltage (3.3V), we can use a combination of resistors to achieve the reduction. We have 10kΩ, 1kΩ and 220Ω resistors. When we use the 220Ω as the R1, the R2 = 427Ω, and when we use the 1kΩ resistor as the R1, the R2 = 1941Ω. So, we choose the 1kΩ as the R1 due to the less error.
The calculate when R1 is 1kΩ as shows following:
![my](https://scontent-lht6-1.xx.fbcdn.net/v/t1.0-9/17991807_446497829033913_5842703353881360604_n.jpg?oh=84965e61f011c9a121fb6148bc675ab4&oe=59908C91)

Then, we create the circuit as we designed.
![connect](https://scontent.flcy1-1.fna.fbcdn.net/v/t31.0-8/17917422_446410355709327_3178558124572420_o.jpg?oh=dd703462ab18cf81273cbe2433293dff&oe=597DB8CE)

图片：：电阻连线：


### Timing diagram
The Timing diagram is shown below that you just need to supply one 10 uS pulse or above to trigger the signal, inside the module, it will send 8 pro 40kHz round electric level with testing the returning wave. Once tested that there is returning wave signal, then it will output echo signal. The pulse width of the echo signal is in direct proportion to the testing distance. Therefore, the distance can be caculated according the duration from the sending signal to receiving signal.

![timing](https://scontent-lht6-1.xx.fbcdn.net/v/t31.0-8/17991399_446511045699258_5635954630163877353_o.jpg?oh=4698908d092a3fc68c0919a7c4e93d39&oe=59920523)

In this circuit, we also need a LED to be the alarm, so that we connect the positive of LED to one GPIO pin and the negative of the LED connect to the ground pin.

So our circuit will be like this following:

图片：整体：

##Application

When we finish this ultrasonic distance sensors device, it could be used in many places to helping people. 
For example, the reason driving me to do this device is that the car's reversing radar is not easy to use when I parking my car into my own private garage.
Although the reversing radar can beep beep beep according to the distance, but it is difficult to define a suitable location. It is important to stop your car in a suitable location in your garage, because ordinary private garages are usually not very large, you can not use the car trunk when the car parked is too close to the back of the wall, and the garage door can not be closed normally when the car park too far from the wall.
So, we could use this device to define the best distance from the car to the wall. Every time when your car driving  at the best position in the garage, the LED will turn on in the front of the car to alarm you the distance to wall and the position is perfect.  
![garage](https://scontent-lht6-1.xx.fbcdn.net/v/t31.0-8/17917389_446514922365537_7538161163458152614_o.jpg?oh=4e978677837816536e0db0bb2af96082&oe=59809BF6)



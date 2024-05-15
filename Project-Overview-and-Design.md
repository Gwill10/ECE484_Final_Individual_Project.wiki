## Project Description
In my group, I was assigned to electrify the plunger of the pinball machine, which was previously a mechanical design where it was pulled back and a rubberband was used to launch the ball into play. I also decided which power supply would be optimal to use and implemented it in the desing. Finally I helped decorate by adding the LED lights. On this page, I will walk through the steps I took to complete these tasks.

## 5V Solenoid
First I had to decide if a 5V solenoid would have enough power to launch the ball into play. I order a 5V solenoid which had a force of about 40g/2mm and was able to draw around .65 amps when activated. The link to the solenoid can be found [here](https://www.amazon.com/dp/B013DR655A?psc=1&ref=ppx_yo2ov_dt_b_product_details) and a picture of the solenoid is dispalyed below. 

<div align="center">
  <img src="https://github.com/Gwill10/ECE484_Final_Individual_Project/assets/94477072/e0ec2557-0627-436b-81fc-79a81792de08" alt="4.5V Solenoid">
  <p>5V Solenoid</p>
</div>

### Components
To control the soleniod with the arduino for testing there are still a couple components needed which are shown below.
* [Arduino Uno](https://core-electronics.com.au/arduino-uno-r3.html)
* [Breadboard](https://core-electronics.com.au/solderless-breadboard-830-tie-point-zy-102.html)
* [5 x Jumper Wires](https://core-electronics.com.au/solderless-breadboard-jumper-cable-wires-75-pieces.html)
* [220 Ω resistor](https://core-electronics.com.au/resistor-kit-1-4w-500-total.html)
* [1N4001 Diode](https://core-electronics.com.au/1n4001-diode-10-pack.html)
* [TIP120 Power Transistors](https://core-electronics.com.au/tip120-power-darlington-transistors-3-pack.html)

### Solenoid Wiring Description
The diagram of how the 5V solenoid was tested is shown below. In this diagram the 220 Ω resistor protects the circuit by limiting current. The diode is placed across the solenoid to protect against voltage spikes when the solenoid is turned off. Lastly the power transistor receives a signal from the Arduino to switch the solenoid on and off, allowing the Arduino to control a higher current required by the solenoid.

<div align="center">
  <img src="https://github.com/Gwill10/ECE484_Final_Individual_Project/assets/94477072/a8c4df7a-0a3c-4215-9f81-28167cd9fc9f" alt="5V Solenoid wiring diagram">
  <p>5V Solenoid wiring diagram</p>
</div>

### Solenoid Problem
After wiring up the 5V solenoid, this [code](https://github.com/Gwill10/ECE484_Final_Individual_Project/blob/main/ECE484_5V_Solenoid_Test.ino) was uploaded to the Arduino board for testing. The code was designed to loop, switching the solenoid on, then waiting a second, then switching the solenoid off and waiting a second. It was found that the 5V solenoid worked well, but it did not have enough power to push the marble into play.

## 12V Solenoid
### Solenoid Wiring Description
Since the 5V solenoid did not end up working, I ordered a 12V solenoid and a 12V 2A power supply that could be plugged into an outlet. I found a helpful [tutorial](https://www.youtube.com/watch?v=nwVRMU9grSI&t=569s) on YouTube that showed how to control a 12V solenoid with an Arduino. After watching the tutorial, I found that it would be better to not use an Arduino for this and just use a push button, which would trigger the solenoid. A diode was used in the circuit to protect the other components from voltage spikes caused by the solenoid. When the current flowing through the solenoid, which is an inductive load, is suddenly interrupted, the collapsing magnetic field generates a high-voltage spike in the opposite direction of the original current flow. This phenomenon is known as back electromotive force (back EMF). The didode in the circuit was placed in reverse, so if there is normal current flowing through the circuit, it does nothing, but if current starts flowing backwards, then the diode stops that current by essentially short-circuiting the solenoid.
<div align="center">
  <img src="https://github.com/Gwill10/ECE484_Final_Individual_Project/assets/94477072/a8b15c34-2185-4da7-bf13-62a1379dbeaa" alt="12V Solenoid wiring diagram">
  <p>12V Solenoid wiring diagram</p>
</div>

### Circuit Problem with New Solution
The problem that I encountered with this circuit is that the push button has 2A flowing through it when the soleiod is activated, and it is not rated for that amount of current. This caused the push button to burn out after a couple presses. This problem could be solved by purchasing a button that is rated for 2A, but there is also another solution, which I have shown in the wiring diagram below.

<div align="center">
  <img src="https://github.com/Gwill10/ECE484_Final_Individual_Project/assets/94477072/5de723a9-5cf1-42d5-93f5-2944f56965ec" alt="12V Solenoid wiring diagram">
  <p>12V Solenoid wiring diagram with MOSFET</p>
</div>

## References
https://core-electronics.com.au/guides/solenoid-control-with-arduino/
https://www.youtube.com/watch?v=nwVRMU9grSI&t=569s









## Project Description
In my group, I was assigned to electrify the plunger of the pinball machine, which was previously a mechanical design where it was pulled back and a rubberband was used to launch the ball into play. I also decided which power supply would be optimal to use and implemented it in the design. Finally, I helped decorate by adding the LEDs. On this page, I will walk through the steps I took to complete these tasks.

## 5V Solenoid
First, I had to decide if a 5V solenoid would have enough power to launch the ball into play. I ordered a 5V solenoid that had a force of about 40g/2mm and was able to draw around 65 amps when activated. The link to the solenoid can be found [here](https://www.amazon.com/dp/B013DR655A?psc=1&ref=ppx_yo2ov_dt_b_product_details) and a picture of the solenoid is displayed below. 

<div align="center">
  <img src="https://github.com/Gwill10/ECE484_Final_Individual_Project/assets/94477072/e0ec2557-0627-436b-81fc-79a81792de08" alt="4.5V Solenoid">
  <p>5V Solenoid</p>
</div>

### Components
To control the soleniod with the Arduino for testing, there are still a couple of components needed, which are shown below.
* [Arduino Uno](https://core-electronics.com.au/arduino-uno-r3.html)
* [Breadboard](https://core-electronics.com.au/solderless-breadboard-830-tie-point-zy-102.html)
* [Jumper Wires](https://core-electronics.com.au/solderless-breadboard-jumper-cable-wires-75-pieces.html)
* [220 Ω resistor](https://core-electronics.com.au/resistor-kit-1-4w-500-total.html)
* [1N4001 Diode](https://core-electronics.com.au/1n4001-diode-10-pack.html)
* [TIP120 Power Transistors](https://core-electronics.com.au/tip120-power-darlington-transistors-3-pack.html)

### Solenoid Wiring Description
The diagram of how the 5V solenoid was tested is shown below. In this diagram, the 220 Ω resistor protects the circuit by limiting current. The diode is placed across the solenoid to protect against voltage spikes when the solenoid is turned off. Lastly, the power transistor receives a signal from the Arduino to switch the solenoid on and off, allowing the Arduino to control the higher current required by the solenoid.

<div align="center">
  <img src="https://github.com/Gwill10/ECE484_Final_Individual_Project/assets/94477072/a8c4df7a-0a3c-4215-9f81-28167cd9fc9f" alt="5V Solenoid wiring diagram">
  <p>5V Solenoid wiring diagram</p>
</div>

### Solenoid Problem
After wiring up the 5V solenoid, this [code](https://github.com/Gwill10/ECE484_Final_Individual_Project/blob/main/ECE484_5V_Solenoid_Test.ino) was uploaded to the Arduino board for testing. The code was designed to loop, switching the solenoid on, then waiting a second, then switching the solenoid off and waiting a second. It was found that the 5V solenoid worked well, but it did not have enough power to push the marble into play.

## 12V Solenoid
### Solenoid Wiring Description
Since the 5V solenoid did not end up working, I ordered a 12V solenoid and a 12V/2A power supply that could be plugged into an outlet. I found a helpful [tutorial](https://www.youtube.com/watch?v=nwVRMU9grSI&t=569s) on YouTube that showed how to control a 12V solenoid with an Arduino. After watching the tutorial, I found that it would be better to not use an Arduino for this and just use a push button, which would trigger the solenoid. A diode was used in the circuit to protect the other components from voltage spikes caused by the solenoid. When the current flowing through the solenoid, which is an inductive load, is suddenly interrupted, the collapsing magnetic field generates a high-voltage spike in the opposite direction of the original current flow. This phenomenon is known as back electromotive force (back EMF). The didode in the circuit was placed in reverse, so if there is normal current flowing through the circuit, it does nothing, but if current starts flowing backwards, then the diode stops that current by essentially short-circuiting the solenoid.
<div align="center">
  <img src="https://github.com/Gwill10/ECE484_Final_Individual_Project/assets/94477072/a8b15c34-2185-4da7-bf13-62a1379dbeaa" alt="12V Solenoid wiring diagram">
  <p>12V Solenoid wiring diagram</p>
</div>

### Circuit Problem with New Solution
The problem that I encountered with this circuit is that the push button has 2A flowing through it when the soleiod is activated, and it is not rated for that amount of current. This caused the push button to burn out after a couple presses. This problem could be solved by purchasing a button that is rated for 2A, but there is also another solution, which I have shown in the wiring diagram below. The solution was to add a MOSFET, which is a type of transistor used for amplifying or switching electronic signals. It has three terminals: the gate, drain, and source. By applying a voltage to the gate, you can control the current flow between the drain and source. So the MOSFET allows us to send a small amount of current to one pin, which then controls a large amount of current through another pin. This allows the push button to control the soleniod without the full 2A flowing through it.

<div align="center">
  <img src="https://github.com/Gwill10/ECE484_Final_Individual_Project/assets/94477072/5de723a9-5cf1-42d5-93f5-2944f56965ec" alt="12V Solenoid wiring diagram">
  <p>12V Solenoid wiring diagram with MOSFET</p>
</div>

### Components
Here are the components needed to control the 12V solenoid.
* [Breadboard](https://core-electronics.com.au/solderless-breadboard-830-tie-point-zy-102.html)
* [Jumper Wires](https://core-electronics.com.au/solderless-breadboard-jumper-cable-wires-75-pieces.html)
* [Logic Level MOSFET](https://www.amazon.com/dp/B07WQWLL34?psc=1&ref=ppx_yo2ov_dt_b_product_details)
* [Push Button](https://www.amazon.com/Gikfun-6x6x5mm-Switch-Button-Arduino/dp/B00R17XUFC/ref=sr_1_3?crid=26S0GONOCOPCE&dib=eyJ2IjoiMSJ9.UnZlPAYRTmzRv8kXcUMgHIG8r1Rrm3GDYmrQnEs_uY8tCXqcbe7AL7ZT0l2t-8bD4XJi3bpUlm_64Dau7qE3XW_UaKYYrhFwLV6v_cASqXQXb70uFnKgSt7NnfscL9i4luAAzDlfKMVAC9oIzDpakvyy_MGP3vnrz0ZPtfs1QdskIVRnLKSwd--37P6kn15BpQXVbfUjUxiNpVwm8v5Q566Vl1p-wzZGv-7DWu5L4popkSyT6DHyJR3EdJ__n24qLWIGaC01ZHAeRqeV8O4UDNlh7HOiJcvPDNV3NEOqunM.jRuVocGrbWl3wyenRTjnNhs5fYBNMgEBC9oN1v_G8CI&dib_tag=se&keywords=arduino+push+button&qid=1715741766&s=industrial&sprefix=arduino+push+button%2Cindustrial%2C94&sr=1-3)
* [Flyback Diode](https://www.amazon.com/MIC-Silastic-Junction-Standard-Rectifier/dp/B07GQCSC7G)
* [10 kΩ Resistors](https://www.amazon.com/EDGELEC-Resistor-Tolerance-Multiple-Resistance/dp/B07QJB31M7/ref=sr_1_1_sspa?crid=2LKYFIA8Z9OZA&dib=eyJ2IjoiMSJ9.6LwS_eL7GUDzrQTHCbHoUhtgD75BE--f41K6RaSHsn44TNW0hac5sCANpl2l7pFhM3tHH9NEEG20bus5FYftDi74R2L55jBfD6DnxeibygG9h_AwMcJwHt9BIwnaomKBmKYNAqQWey28pwYSdTeNlIEp9ymbDTa9NWUjEW7FfiAhno4g777yDOdAlEzv5s0_akLPp74JqmrovrMvJhKHQl3WWwxIc2w2xV8ml90EP0Tmo7Xw9zngygc-jlRrYlB5eRj0666VNuu17r9VEwRuEJBeqN3CAnPtYmvmM2mdHns.n7b2tXwFjN0HdRhNzIhGft_9U5ChZ1KsUk26n_zEE84&dib_tag=se&keywords=10k+ohm+resistor&qid=1715741832&s=industrial&sprefix=10+kohm+resistot%2Cindustrial%2C97&sr=1-1-spons&sp_csd=d2lkZ2V0TmFtZT1zcF9hdGY&psc=1)
* [12V/2A Power Supply](https://www.amazon.com/dp/B077PW5JC3?psc=1&ref=ppx_yo2ov_dt_b_product_details)
* [12V Solenoid](https://www.amazon.com/FainWan-Electromagnet-JF-0530B-keepping-Solenoid/dp/B09L6ZXY61/ref=sr_1_2_sspa?dib=eyJ2IjoiMSJ9.BIP5V2fUDPePrM6d4OLKlvUrOb-dE5Xj3JJXpxAnVo88ip-A6KeZVd_-Tg8aPkEpHX3tDru0UmpwJ_qDoEnenQSHzM8N6LdNBzwRCJTM2vBoWXe3UGGzFB32Egq-Coa3AgzjI_vc-O1CSuElJZ9ifjgZwd1rOjBuc4l-blPTwgYUyuBTm9ileuQQoXkEqQ7ZQmsjpUlu_B_s7DkaUvN8hGJ-moSzfQ2L62vdfI_DmHU.qnmfzhChmKAKCqPfaQZHk8glwgoGcffK31mKzuO224s&dib_tag=se&keywords=12v+solenoid&qid=1715741701&sr=8-2-spons&sp_csd=d2lkZ2V0TmFtZT1zcF9hdGY&psc=1)

### Final Circuit
Shown below is the final design of the circuit with the solenoid. In the image, there is a 3A fuse connected to the right side of the MOSFET that was taken out since it wasn't needed. 
<div align="center">
  <img src="https://github.com/Gwill10/ECE484_Final_Individual_Project/assets/94477072/121e277a-a606-409c-b2a9-f72b06effd2a" alt="Circuit with 12V solenoid" width="600">
  <p>Circuit with 12V solenoid</p>
</div>

Once the final design of the circuit was complete, I took out the push button that was originally in the circuit and soldered a larger button that could be connected to the side of the pinball machine, which is shown below. When the button is pressed, the solenoid is activated, and a ball is launched into play.
<div align="center">
  <img src="https://github.com/Gwill10/ECE484_Final_Individual_Project/assets/94477072/1d656cb4-5e8e-4776-bf7b-efbfa3c9f01c" alt="ECE484_Pinball_Button" width="600">
  <p>Push button to activate plunger</p>
</div>

### Plunger Demo Video
<div align="center">
  <a href="https://youtube.com/shorts/v7n4OeOehnQ?feature=share">
    <img src="https://img.youtube.com/vi/v7n4OeOehnQ/0.jpg" alt="Plunger Demo Video" width="400">
  </a>
</div>

## LED Lights
### Wiring Description
After completing the design of the plunger, I turned my attention to enhancing the pinball machine with additional features. I decided to incorporate LEDs around the interior to create a visually striking and engaging experience for the user. I connected the lights straight to the breadboard, which supplied power to the plunger. The wiring diagram is shown below. 

<div align="center">
  <img src="https://github.com/Gwill10/ECE484_Final_Individual_Project/assets/94477072/9cb59937-3b9e-478e-b119-fbafd4c0e612" alt="ECE484 Pinball Machine">
  <p>Wiring diagram with LEDs</p>
</div>

### Final product 
Below is an image of the pinball machine with the LEDs attached.
<div align="center">
  <img src="https://github.com/Gwill10/ECE484_Final_Individual_Project/assets/94477072/968e7f47-78c7-4502-a1fe-8e7f0ef40674" alt="ECE484 Pinball LEDs" width="600">
  <p>Pinball machine with LEDs</p>
</div>

### LED Power Problem
One issue I encountered while implementing the LEDs was insufficient power from the power supply. After connecting the LEDs, I tested the plunger and noticed that the lights would sometimes turn off when the plunger was activated. This indicated that the power supply lacked the necessary amperage, especially since the flippers were also going to be connected to it. To address this, I upgraded to a [12V/5A power supply](https://www.amazon.com/dp/B01GEA8PQA?psc=1&ref=ppx_yo2ov_dt_b_product_details) from the previous [12V/2A supply](https://www.amazon.com/dp/B077PW5JC3?psc=1&ref=ppx_yo2ov_dt_b_product_details) to ensure adequate power for all components.

## References
https://core-electronics.com.au/guides/solenoid-control-with-arduino/

https://www.youtube.com/watch?v=nwVRMU9grSI&t=569s









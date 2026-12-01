# 16x32 LED Matrix for Arduino Mega

<img src="RGB_LED_Panel_Matrix_Tutorial_32x64.jpg" width="600">

LED Matrices come in many sizes. 

At hackSpace, we have the **16x32 LED Matrix**:

- 2048 pixels (6144 total LEDs) 32x64 pixel panel with 1:16 scan rate measuring 5x10"

-----------
## HARDWARE

- 16x32 LED Matrix

- Power Supply (use only the one provided with the KIT)

- Power connector (provided with the KIT)

- IDC connector (provided with the KIT)

- Arduino MEGA (Arduino UNO doesn't have enough capacity)

-----------
## WIRING

1) Plug ***the Matrix Power cable*** into the ***Matrix Power slot***. See images below:
    
<img src="power_pin.jpg" width="200"> <img src="Matrix_powerCable.png" width="200">

2) Identify the IDC connector. There is a **red mark** on it, this is a reference for the following wiring. 

<img src="connector.jpg" width="500">

3) Using jumper wires, follow the wiring connections (between the Arduino MEGA and IDC connector)as in the images below.

<img src="connector_jumpers.jpg" width="400"> <img src="MATRIX_ArduinoWiring.png" width="500">

<img src="MATRIX_IDC-connector_wiring.png" width="500">

4) Identify the MATRIX's INPUT pin slot, see image below. Be careful! We will use INPUT (not OUTPUT).

<img src="input_pin.jpg" width="300">

5) Hook up the non-connected side of the IDC connector to the MATRIX's INPUT. Your connections should look like this:

  <img src="final_view.jpg" width="400">

6) Finally, Power the Matrix using the provided Power Supply.

  <img src="Matrix_PowerSupply.jpg" width="400">


-----------
## More about the LED Matrix

[Sparkfun hookup Guide](https://learn.sparkfun.com/tutorials/rgb-panel-hookup-guide/all)

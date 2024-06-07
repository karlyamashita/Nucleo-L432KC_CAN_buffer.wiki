Welcome to the Nucleo-L432KC_CAN_buffer wiki!

## This project will show you how to create a CAN data buffer.
1. How to create a CAN data structure for both Rx and Tx data.
2. A Docklight file is provided to send commands to change the CAN data for specific CAN ID's
3. We will set the CAN controller for loopback mode so there is no need for a CAN transceiver.
4. We'll monitor for a Chrysler vehicle ID's. We'll monitor the CAN bus for **PowerMode** ID (the Key status). When the CAN data indicates the vehicle is in **ACC** or **RUN** mode, we turn on the onboard LED.

## Hardware
1. [NUCLEO_L432KC](https://amzn.to/4bTMLtt)

## Software
1. [Docklight](https://docklight.de/)
2. You can use other serial terminal programs but you'll have to manually type the commands.

## Starting a new STM32CubeIDE project
1. 

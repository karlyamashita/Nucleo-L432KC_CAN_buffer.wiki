Welcome to the Nucleo-L432KC_CAN_buffer wiki!

## Queue Buffer creation
This project will show you two technics on how to save CAN messages and UART messages to a queue buffer.
### For CAN
1. Learn to create a CAN data structure for both CAN Rx and Tx messages.
2. We will set the CAN controller for loopback mode so there is no need for a CAN transceiver.
3. We'll monitor for Chrysler/Dodge vehicle ID's. We'll monitor the CAN bus for **PowerMode** ID (the Key status). When the CAN data indicates the vehicle is in **ACC** or **RUN** mode, we turn on the onboard LED.
4. Learn how to set up CAN interrupt to receive and transmit.
5. A Docklight file is provided to send commands to change the CAN data for specific CAN ID's. **Note:** You can use other serial terminal programs but you'll have to manually type the commands.
### For UART
1. This will show you how to create a UART data structure for both Rx and Tx messages. 
2. Learn how to use UART interrupt to receive and transmit messages. 
3. Learn how to find the end of a string commands by looking for a delimiter.
4. 

## Hardware
1. [NUCLEO_L432KC](https://amzn.to/4bTMLtt)

## Software
1. [STM32CubeIDE](https://www.st.com/en/development-tools/stm32cubeide.html)
2. [Docklight](https://docklight.de/)
3. The file for Docklight is **STM32G431RB_CAN_Test.ptp** which is included in this repository

## Starting a new STM32CubeIDE project
1. 

# Document still in progress
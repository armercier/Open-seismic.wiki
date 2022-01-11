![GiGUL](https://github.com/armercier/Open-seismic/blob/main/GIGul.png)

# Welcome to the Open-seismic wiki!
In this wiki page you will find details about the Open-seismic project goals, design guidelines and current stage of developement. The details about the librairy used in the projects can be found in the _command_ and _ad7768_ pages.

# What

 The Open Seismic hardware initiative is to design an open source VSP tool that is modular and can be reused or adapted by other research group for their purposes. This repo is hosting the software required to operate the electronics of the VSP tools. In particular the systems in composed of :

- Analog accelerometer from Silicon Design (SI1521L)
- AD7768 multi-channel Delta-Sigma 24 bits ADC
- THVD8000 Frequency modulated RS-485
- Teensy 4.0 MC

![Scheme](https://github.com/armercier/Open-seismic/blob/main/schema_avec_communication.png)

There are multiple Workers (capsule) but only one master uphole.

# Design guidelines
This basic software is the first prototype of the control software. Only the essentials functions are implemented. This software looks at doing 2 things in particular:

- Ease of use and high-level function to operate the system [main.py and mainMaster]
- High-speed acquisition of seismic signal from the ADC (32 kHz) [mainSlave]

![software scheme](https://github.com/armercier/Open-seismic/blob/main/software.png)

# Principal elements in master scripts:

## main.py
- Read the input of the terminal
  - arm
  - harvest
  - exit
- Transform the data from 24 bits to voltage. The values are hardcoded
- plot the results of the the harvested data (only 2 slaves for now)


## mainMaster

- Read the serial from PC and read the command
 - If the arm command is detect the trigger interrupt is activated
 - If the trigger is detected, a signal is sended to the slaves and the trigerred state is turned off
- If the harvest data command is detected the flag waitForData is activated

The script uses the functions of the _command_ librairy to communicate with the slaves. When the master waits for a slave response the function _readCommand_ of the _command_ librairy is used to detect the incoming command type from the slave.

## mainSlave
 


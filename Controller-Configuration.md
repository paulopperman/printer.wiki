# Hardware

![Controller Picture](https://github.com/paulopperman/printer/assets/6299162/8ecc0c4f-0e17-41af-b93d-c6df28684306)

## Raspberry Pi 4B Single Board Computer (SBC)
The SBC is installed to provide additional computing, networking, and display capacity.  
[Duet SBC Documentation](https://docs.duet3d.com/en/User_manual/Machine_configuration/SBC_setup)  

## Duet 3 Mainboard 6HC
The Duet 3 Mainboard is the core controller for the system.  It has motor drivers and various sensor input/output connections, and communicates with extension boards via a CAN bus.  The installed mainboard is version 1.01.  
[Duet3 Mainboard 6HC Documentation](https://docs.duet3d.com/Duet3D_hardware/Duet_3_family/Duet_3_Mainboard_6HC_Hardware_Overview)  

**Connections**
|Port|Function|
|-|-|
|Driver 0| Z0 motor|
|Driver 1| Z1 motor|
|Driver 2| Z2 motor|
|Driver 3| Z3 motor|
|Driver 4| Z4 motor|
|Driver 5| Z5 motor|
|IO_0| |
|IO_1| |
|TEMP 1| |
|OUT 4| |
|OUT 5| |
|CANFD-1| CAN Bus|
|POWER IN| 24VDC Power Supply|



## Duet 3 Expansion HC
### Board 1
### Board 2
### Board 3
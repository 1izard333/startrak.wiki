# **Payload Board**


## **Schematics**

### GPS Schematic 
![image](https://github.com/1izard333/startrak/assets/170267789/04f95630-616d-436f-aaf5-cc9066ed8152)


### Memory Schematic
![image](https://github.com/1izard333/startrak/assets/170267789/488d4dc6-6ec9-44d1-bd3d-70c1473b70a0)


### MCU Schematic
![image](https://github.com/1izard333/startrak/assets/170267789/7e69e6f3-0b72-437b-8a1d-d56b4f147a01)


## **Component Overview**
### SAM-M10Q
[Datasheet](https://github.com/1izard333/startrak/blob/main/componentDocuments/SAM-M10Q_DataSheet.pdf)

[Integration Manual](https://github.com/1izard333/startrak/blob/main/componentDocuments/SAM-M10Q_IntegrationManual.pdf)

SAM-M10Q patch-antenna module features the u-blox M10 standard precision GNSS platform and provides exceptional sensitivity and acquisition time for all L1 GNSS signals

> **VCC**: connected to 3.6v for power, has 100uf decupling capacitor (is capacitor the correct orientation???)

> **VIO**: connected to the 3.6v power supply

> **VBCKP**: connected to the 3.6v power supply

> **RESET**: to be left open as there is an internal pull up resistor so no external one is required 

> **SAFEBOOT**: leave open if not used 

> **RXD**: connected to MCU by offsheet connector, add 220 ohm resistor to help with noise filtration 

> **TXD**: connected to MCU by offsheet connector, add 220 ohm resistor to help with noise filtration

> **SCL**: connected to MCU by offsheet connector

> **SDA**: connected to MCU by offsheet connector

> **EXTINT**: leave open if not used

> **TIMEPULSE**: ??? (leave open if not used)

> **GND**: all GND are grounded



### SAM-M8Q

[Datasheet](https://github.com/1izard333/startrak/blob/main/componentDocuments/SAM-M8Q_DataSheet.pdf)

[Integration Manual](https://github.com/1izard333/startrak/blob/main/componentDocuments/SAM-M8Q%20Hardware%20Integration%20Manual.pdf)

The u-blox concurrent SAM-M8Q GNSS patch antenna module benefits from the exceptional performance of the u-blox M8 multi-GNSS engine. The SAM-M8Q module offers high sensitivity and minimal acquisition times in an ultra-compact form factor.

> **VCC**: connected to 3.6v for power, has 100uf decupling capacitor 

> **VCCIO**: connected to the 3.6v power supply

> **VBCKP**: connected to the 3.6v power supply

> **RESET**: left open as not used, not driven high as instructed by integration manual 

> **SAFEBOOT**: leave open if not used 

> **RXD**: connected to MCU by offsheet connector, add 220 ohm resistor to help with noise filtration

> **TXD**: connected to MCU by offsheet connector, add 220 ohm resistor to help with noise filtration

> **SCL**: connected to MCU by offsheet connector

> **SDA**: connected to MCU by offsheet connector

> **EXTINT**: leave open if not used 

> **TIMEPULSE**: ???? (leave open if not used) 

> **GND**: all GND are grounded



### CAM-M8Q

[Datasheet](https://github.com/1izard333/startrak/blob/main/componentDocuments/CAM-M8-FW3_DataSheet.pdf)

[Integration Manual](https://github.com/1izard333/startrak/blob/main/componentDocuments/CAM-M8-Integration-Manual.pdf)

> ******VCC******: connected to 3.6v for power (peak power as instructed by manual), has 100uf decupling capacitor 

> ******VCCIO******: connected to the 3.6v power supply

> ******VBCKP******: connected to the 3.6v power supply

> ******RESET******: left open as called by integration manual, was going to add pull up resistor however it is advised against

> ******EXTINT******: left open as it is not in use, called by integration manual

> ******DSEL******: left open as called by integration manual, was going to add pull up resistor however it is advised against

> ******LNA EN******: left open as it is not in use, called by integration manual

> ******TIMEPULSE******: ???

> ******RXD******: connected to MCU by offsheet connector, includes 220 ohm resistor as instructed by manual 

> ******SCL******: connected to MCU by offsheet connector

> ******SDA******: connected to MCU by offsheet connector

> ******TXD******: connected to MCU by offsheet connector, includes a 220 ohm resistor as instructed by the integration manual 

> **SAFEBOOT**: leave open as instructed by the integration manual 

> **RF OUT**: connected to RF IN as the internal antenna is being used 

> **RF IN**: connected to RF OUT as the internal antenna is being used

> **RESERVED (2, 28)**: leave open as instructed by the integration manual

> **GND**: all GND are grounded


### TMS320F280049CPZS

[Datasheet](https://github.com/1izard333/startrak/blob/main/componentDocuments/tms320f280049c.pdf)

[Integration Manual](https://www.ti.com/lit/ug/sprui33h/sprui33h.pdf?ts=1719900727440&ref_url=https%253A%252F%252Fwww.google.com%252F)



### Oscillator

### System Supervisory Circuit

### SD Card

### GPIO Header Pins

## **PCB Design**
# **Payload Board**


## **Schematics**

### GPS Schematic 
![image](https://github.com/1izard333/startrak/assets/170267789/04f95630-616d-436f-aaf5-cc9066ed8152)


### Memory Schematic
![image](https://github.com/1izard333/startrak/assets/170267789/488d4dc6-6ec9-44d1-bd3d-70c1473b70a0)


### MCU Schematic
![image](https://github.com/1izard333/startrak/assets/170267789/e16dd761-3574-4d77-b90e-8ef280a885f5)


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

The u-blox concurrent CAM-M8 series GNSS antenna modules benefit from the exceptional performance of the u-blox M8 multi-GNSS (GPS/QZSS, GLONASS, GALILEO and BeiDou) engine in an industry proven form factor. The CAM-M8 modules offer high sensitivity and strong signal levels in an ultra-compact form factor. 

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

> **GPIO 15 – 17, 24 – 34, 39 - 40, 56 - 59** : all General Purpose I/O pins that are not in use and left open 

> **XRSn**: connected to System Supervisory circuit component – utilized LaunchPadXL schematic for this decision and hook up 

> **VDDIO(3, 47, 70, 88)**: 0.01uf decoupling capacitor on each pin – based off data sheet and LaunchPadXL schematic 

> **VDD(4, 46,71, 87)**: 1.2-V Digital Logic Power Pins. TI recommends placing a decoupling capacitor near each VDD pin with a minimum total capacitance of approximately 20-µF, so I put a 0.01-uf decoupling capacitor on each pin as this is what the LaunchPadXL schematic had

> **VSS(5, 45, 72, 86)**: Digital ground

> **VDDA(11, 34)**: 3.3-V Analog Power Pins. Place a minimum 2.2-µF decoupling capacitor to VSSA on each pin. Placed 0.01-uf capacitor on each pin to maintain consistency. 

> **VSSA(12, 33)**: Analog Ground

> **A0 – A9, B0 - B4, C0 – C5 & C14**: all of these are ACD input pins which I will not need to use so I made the decision to just ground all these pins to stop any signals interruptions/disturbances

> **All PGA(#)_GND**: all grounded

> **All PGA(#)_IN**: these are PGA input pins which I will not be using, so I have grounded all of these pins 

> **VREFHIA, VREFHIB, VREFHIC(24, 25)**: ADC High Reference; Grounded as I am not using ADC

> **VREFLOA, VREFLOB,VREFLOC**: ADC-C Low Reference; Grounded as I am not using ADC

> **FLT2**: must be left unconnected  

> **FLT1**: must be left unconnected  

> **TCK**: JTAG test pin, connected to header for testing opportunity 

> **GPIO37/TDO**: JTAG test pin, connected to header for testing opportunity 

> **TMS**: JTAG test pin, connected to header for testing opportunity 

> **GPIO35/TDI**: JTAG test pin, connected to header for testing opportunity 

> **GPIO18_X2**: connected to the external oscillator component and based off the LaunchPadXL schematic

> **X1**: crystal oscillator input, connected to the external oscillator component and based off the LaunchPadXL schematic 

> **VREGENZ**: Internal voltage regulator enable with internal pulldown. Tie directly to VSS (low) to enable the internal VREG

> **VDDIO_SW**: 3.3-V Supply pin for the internal DC-DC regulator. Tied to VDDIO and .01 uf capacitance based off the LaunchPadXL schematic 

> **GPIO23_VSW**:” General-Purpose Input Output 23. This pin is configured for DC-DC mode by default. If the internal DC-DC regulator is not used, this can be configured as General-Purpose Input Output 23 by disabling DC-DC(DCDCCTL.DCDCEN = 0) and clearing their bits in GPAAMSEL register. This pin has an internal capacitance of approximately 100 pF. TI Recommends using an alternate GPIO, or using this pin only for applications which do not require a fast switching response.” Left floating as I am not sure what to do to it as of right now

> **VSS_SW**: Internal DC-DC regulator ground. Always tie this pin to the VSS pin.

> **GPIO22_VFBSW**: “General-Purpose Input Output 22. This pin is configured for DC-DC mode by default. If the internal DC-DC regulator is not used, this can be configured as General-Purpose Input Output 22 by disabling DC-DC(DCDCCTL.DCDCEN = 0) and clearing their bits in GPAAMSEL register.” Left floating as I am not sure what to do to it as of right now

> **GPIO0**: SCL input pin for GPS

> **GPIO1**: SDA input pin for GPS

> **GPIO2**: SAM-M10Q RXD 

> **GPIO3**: SAM-M10Q TXD

> **GPIO4**: SAM-M8Q RXD

> **GPIO5**: SAM-M8Q TXD

> **GPIO6**: CAM-M8Q RXD

> **GPIO7**: CAM-M8Q TXD

> **GPIO8**: SAM-M10Q Timepulse

> **GPIO9**: SAM-M8Q Timepulse

> **GPIO10**: CAM-M8Q Timepulse 

> **GPIO11**: CS input

> **GPIO12**: MOSI

> **GPIO13**: SCK

> **GPIO14**: MISO



### Oscillator

All pin connections for this comm=ponent are based off that of the LaunchPadXL schematic 

### System Supervisory Circuit

All pin connections for this comm=ponent are based off that of the LaunchPadXL schematic

### SD Card

### GPIO Header Pins

## **PCB Design**
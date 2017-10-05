# HY-TTC 50/60/90/94/36X/48X/48XS 

## Characteristics

### Positive Power Supply (BAT+)  

| Connector Pin Number | Function |
| -------------------- | -------- |
| P101 | Battery (+) Supply Input for Internal Electronics (connected to
ADC for voltage monitoring) |
| P127 | Battery (+) Supply Input for Power Stages |
| P128 | Battery (+) Supply Input for Power Stages |    

![Bat+](https://github.com/TimothyLe/SRE2017/blob/master/images/bat_pos.PNG)  

**Function Description** 
1 power pin = supplies internal electronics  
2 power pins = parallel with 2.5mm² wires for total supply current of 25A  

*To operate, use at least pin 101 and either pins 127 or 128. If total load current of power stages is >17A, then use both pins are used.*   

Nominal supply voltage for full operation is 9 to 32V, including both supply voltage ranges for 12 and 24V battery operation. In this range, all I/Os work.  
Transients exceeding this voltage are suppressed up to non-destructive limits found in max ratings.  

For 12V systems, CPU works down to 4V (voltage droo until starter motor makes its first turns and battery protection limits function to 1 second).  

| Symbol | Parameter | Note | min | max | Units |
| ------ | --------- | ---- | --- | --- | ----- |
| Cin | Capacitance load at input |   |    | 500 | uF |
| Uin | Supply voltage for full operation |   | 9 | 32 | V |
| Tcrank | Max. duration low battery voltage below 9V without CPU reset | 1 | 1000 | 1000 | ms |
| I in-idle | Supply current of unit without load | 2,3 | | 0.2 | A |
| I in-idle | Supply current of unit without load | 2,4 | | 0.14 | A |
| I in-idle | Supply current of unit without load | 2,5 | | 0.1 | A |
| I in-STBY | Standby supply current (KL15 off) | 6 | | 0.5 | mA |
| I in-STBY | Standby supply current (KL15 off) | 7 | | 1.0 | mA |  

### Negative Power Supply (BAT-) 

| Connector Pin Number | Function |
| -------------------- | -------- |
| P101 | Battery (+) Supply Input for Internal Electronics (connected to
ADC for voltage monitoring) |     

![Bat-](https://github.com/TimothyLe/SRE2017/blob/master/images/bat_neg.PNG)  

Max supply current is 17 A

### Analog GND
| Connector Pin Number | Function |
| -------------------- | -------- |
| P133 | Analog Ground |
| P134 | Analog Ground |
| P145 | Analog Ground |
| P146 | Analog Ground |    

![Analog GND](https://github.com/TimothyLe/SRE2017/blob/master/images/analog_gnd.PNG)   

Analog sensor supply pins GND connection. I out-max (permanent current per pin) is 2A.

### Digital GND
| Connector Pin Number | Function |
| -------------------- | -------- |
| P270 | Digital Ground |
| P276 | Digital Ground |
| P277 | Digital Ground |   

![Digital GND](https://github.com/TimothyLe/SRE2017/blob/master/images/digital_gnd.PNG)  

Digital sensor supply pins for GND connection or GND connections for switches. Can be used as sensor supply GND for light loads. I out-max (permanent current per pin) is 2A.

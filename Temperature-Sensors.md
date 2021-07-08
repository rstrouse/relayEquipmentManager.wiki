# Temperature Sensor Support
Temperature sensor support in REM can be accomplished using the I2c or SPI bus.  The choice for which one to use typically depends on your understanding of the bus topologies.  For those of you who do not yet have an Analog to Digital converter I would suggest using I2c to get the job done and we will focus on using this to create and read the sensors.

# Hardware
REM has built in support for 10k thermistors.  The algorithms to convert the resistance from the thermistor are built in and REM will calculate the temperature from the resistance for you.  There is also support for Atlas EZO-RTD and EZO-HUM which may be the right choice for you and really only involves adding the appropriate EZO devices to your Raspberry pi stack.

## Suggested Parts List
This parts list will give you the ability to connect up to 4 temperature probes to your pi.
1 - ADC: You can use any I2c controller for this but the easiest ones to implement are based upon the Texas Instruments ADS11x5 chip.  There are also a number of pi hats that make the job as simple as plugging it into the pi.  You may also use one of the several automation cards out there that have a 0-10v inputs to read the probe.  As of this writing only the ADS1115 and ADS1105 hats are supported.  We have not written the driver for the ADS1256 chip yet.
Some Suggested Hats
* Seeed Studios 4-Channel 16-bit ADC - [ADC Hat](https://www.seeedstudio.com/4-Channel-16-Bit-ADC-for-Raspberry-Pi-ADS1115.html)
* Pimoroni Automation Hat - [Automation Hat](https://shop.pimoroni.com/products/automation-hat)
* Sequent Microsystems MEGA-IND - [Mega IND](https://sequentmicrosystems.com/products/raspberry-pi-industrial-automation?variant=37993168666819)

2 - Thermistor: If you desire to read the water temperature on your pool with REM we suggest you get a 10k thermistor that is either encased in plastic or uses a stainless steel thermowell.  In any case both of these are installed by drilling a small hole into your somewhere after your filter then simply clamped to the pipe.  The ones designed for pool water temperature are the easiest to install.
Some Suggested Thermistors (Anything that is a 10k thermistor)
* Pentair 520272
* Hayward GLX-PC-12-KIT

3 - Resistor: We will be using a voltage divider circuit to connect the sensor to the ADC.  For this you will need a 10kOhm 1/4 watt or 1/2 watt resistor.

## Setting up the Hardware
In order to read a temperature probe you will need something that converts the resistance of the probe into digital values.  These are analog to digital converters (ADCs).  If you are reading this and think wow that is some really complicated stuff ignore the name and simply know that it is just something that you will be connecting the probe to.  

But hold on a minute.  We will not be connecting the thermistor directly to the ADC.  In order to read the resistance of the thermistor we need something called a voltage divider circuit.  It is really easy so do not fret.  If you have done a web search you may have come across lengthy discussions regarding bridge dividers and crazy schematics but I have boiled it down to a simple schematic for you.

![image](https://user-images.githubusercontent.com/47839015/124990826-b913db80-dff5-11eb-9ce0-80686d40bb90.png)

So what you are looking at is the basic wiring hookup.  The terminal block terminals shown have some abbreviations so I will describe where these come from if your hat does not have an easy setup like the one shown.
* 3v3 - This is the 3 volt connection on the Raspberry pi.  On the Raspberry Pi 40-pin connector they are pin #s 1 or 17.  For convenience many of the hats have a terminal to connect to this.  If it has one use that.

![image](https://user-images.githubusercontent.com/47839015/124991511-9b934180-dff6-11eb-8c2d-ab0087fa6f01.png)
* AIN[0-3] - These are the Analog Inputs for the ADC.  For the ADS11x5 series ADCs there are 4 of them labeled 0-3.
* GND - This is the ground from the Raspberry Pi.  On the 40-pin Raspberry Pi connector they are pin #s 6, 14, 20, 25, 30, 34, or 39.  If your ADC hat has a ground use that.

![image](https://user-images.githubusercontent.com/47839015/124992083-5e7b7f00-dff7-11eb-98c6-168df7b1210d.png)

Now that you are familiar with the connection points, connect a 10kOhm resistor to the 3v3 connection. Then connect the other end of this to one of the AIN[0-3] connections for the ADC.  Finally, connect one wire from the thermistor to this same AIN[0-3] connection and the other wire to GND.  While it typically doesn't matter which thermistor wire goes where, if you have a black wire connect it to the GND and if you have a red or white wire connect it to the AINx.  There you have it you have divided the voltage and conquered.  In simple terms what we have done is to "pull-down" the 3v3 voltage to 0 using the 10kOhm resistor so that we are measuring only the remaining voltage after the thermistor has had its way with it.

## Software
If you made it to here your hardware should all be configured meaning the thermistors that you want the temperature from have been wired to the ADC and the Raspberry Pi has been turned back on.  If you are using an I2c or SPI hat make sure you enable the interface on your Raspberry Pi.  There are a ton of step by steps out there so I won't write another but here is one that uses pictures.
[Enable I2c](https://learn.sparkfun.com/tutorials/raspberry-pi-spi-and-i2c-tutorial/i2c-on-pi)

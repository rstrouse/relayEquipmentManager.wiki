# Sequent Smart Fan

The [Sequent Smart Fan](https://sequentmicrosystems.com/products/raspberry-pi-fan) can be used to cool your Raspberry Pi.  

## Setup

### Add to I2C Bus
The Smart Fan should show up on ID 3 for the first fan, or ID 4 if you change the jumper to make this a second fan.
![Sequent Smart Fan Setup](https://user-images.githubusercontent.com/1646840/132527708-884a4867-18f7-4d8e-b323-828502fb6174.png)

### Device Screen
Once you save the device the following information/options will be available:

![image](https://user-images.githubusercontent.com/1646840/132532953-fab10ec4-df79-44bc-95f4-37fef2ad7a29.png)

#### Device Info 
1. Hardware and firmware version
2. CPU Temp - Unlike the BAS/BAH, the Smart Fan does not have built in support for reading the Raspberry Pi CPU temperature.  To input this temperature, create a feed from the BAS/BAH or use the `CPU Temperature (Linux)` generic device.

#### Readings
1. Fan Temp - Temperature that the hat senses (not the Pi CPU)
2. Fan Power as read from the hat as a percentage 0-100%

#### Settings
1. Fan Safe Temp - This temperature can be set and if the Fan Temp reaches this temperature, the Fan Power will automatically be set to 100%. Note - values will convert if you change the units but acceptable ranges are 30-80°C, 86-176°F, or 303°K to 353°K
2. Units - Can be set to Celsius, Fahrenheit, or Kelvin.  Note - this only changes the display value; the hat will always be sent values in Celsius.
3. Blinky Light - Turns on/off the light on the Smart Fan Board.  When enabled, if the fan is off, the LED blinks 1 time per second; when the fan is turned on, the LED blinks between 2 to 10 times per second, proportional with the speed of the fan.
4. Polling Interval - How often (in ms) should the script run to read the values/update the fan power.
5. Fan Power Script - This is a plain javascript function that enables you to be as creative as you want in setting the fan speed.  The backend code will round any decimals to the nearest integer and bound the values to 0-100%.

The script has access to the following variables:
* values.units - C, F or K.
* values.fanTemp - Current temperature read by fan hat (in selected units)
* values.fanPower - Current set fan power (1-100)
* options.readInterval - Amount of time (ms) between script evaluation and device polling
* options.fanSafeTemp - See above
* options.blink - See above
* options.units - [Use values.units in favor of this]
* info.cpuTemp - CPU Temperature from incoming feed, if enabled

Examples (examples here represent F values):
* Off: `return 0;`
* Constant power @ 33%: `return 33;`
* Stair-step based of fan temp: 
   ```js
   if (values.fanTemp > 100) { return 33; }
   else if (values.fanTemp > 120 { return 50; }
   else if (values.fanTemp > 150 { return 100; }
   else return 0;
   ```
* Linear progression based on cpu temp:
  ```js
  // will start at 100 degrees and constantly increase speed until 180 degrees at which point it will remain at 100%;
  // will evaluate to 0 below 100 because of the bounding on REM
  let slope = 1.2 / 1;
  return slope * info.cpuTemp - 120;
  ```
  ![image](https://user-images.githubusercontent.com/1646840/132542504-b81bc817-f70c-4bc3-a0ad-7ed3a1406be2.png)
* Log curve based on cpu temp:
  ```js
  // will start at ~100 degrees and increase logarithmically until 180 degrees
  // Plug this into a graphic app like Desmos.com: y=a\log_{b}\left(x-h\right)+k
  let b = 1.6;
  let a = 10;
  let h = 100;  // lower bound of temperature; below this will be 0
  let k = 5;
  let logBase = 1 / Math.log(b);
  let log = Math.log(Math.max(0.1, info.cpuTemp-h)) * logBase;  // the Math.max is necessary to avoid infinity or isNaN errors
  return a*log + k;
  ```
   ![image](https://user-images.githubusercontent.com/1646840/132547041-e01e733b-93e1-4cea-b576-24ad4b2542c6.png)
* Exponential curve ramping up with hotter temps:
  ```js
  // will start at 0 degrees and increase logarithmically until 167 degrees at which point it will reach 100%
  // Plug this into a graphic app like Desmos.com: y=a\left(1.025^{x}\right)
  let a = 1.6;
  let b = 1.025
  return a*(Math.pow(b,info.cpuTemp));
  ```
  ![image](https://user-images.githubusercontent.com/1646840/132568770-e84d2df5-03cd-4034-a1e0-4e7a10cc9134.png)


  


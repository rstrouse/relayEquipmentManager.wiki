# Multi-Relay Board

A number of I2c multi-relays are supported in REM.  Their configuration is fairly straightforward and allows you to easily configure them for use.  First you must consider the type of relay you are installing.  Relays are typically low level or high level triggered.  The way they are triggered determines what signal is required to close the contacts.  The reason why this is important is that you need to set up your relays so that you have the expected relay position when the power is off.  

So for a relay that is low level triggered, these relays are often closed when a signal is not being supplied to the relay controller.  This means that the relay will be engaged during boot up.  Changing this behavior often involves applying pull-up resistors and inverting the normally open/closed behavior of the relay in question.  The reason why some relays are designed this way is because it requires less power for relays that are typically in the closed position.

As a general rule of thumb relays that are hats attached to your raspberry pi are high level triggered and those that are controlled via MCP or PCF interfaces are low level triggered.  In the end either will work but if you want your relays to be in the open position when there is no power or the pi is booting up it will require additional work not covered here to make that happen with a low level triggered relay board.

## Setup
To configure your relay board you must know the I2c address that the board resides.  The easiest way to do this is RTFM for your relay board or relay controller.  You also can call `i2cdetect -y 1` to list all the devices on I2c bus number 1.  If you have configured another I2c bus change the 1 to the bus number you created.  From there you will see the device listed.

REM will most often detect the all the I2c devices on the bus but there are conditions where is may not detect the hardware.  This is because some devices do not report when REM asks them if they are there.  If it doesn't auto-detect simply hit the + symbol on the devices list and enter the decimal value for the I2c address.  NOTE: i2cdetect will output hex addresses you must convert the hex address to decimal.  If you don't know how to do this google `Hex to Decimal`.

Once you have determined the address for the multi-relay board simply select that address from the devices list.  Check the Is Active checkbox and choose Multi-Relay board from the Device dropdown.  Then press Save Device.

![image](https://user-images.githubusercontent.com/47839015/142659664-9be0c5ac-24ba-4a18-bf33-fd974348ba48.png)

The screen will change and allow you to select the controller type for your relay board.  Once you have made your selection press Save Device.  The individual relays will then be displayed on the screen. 

![image](https://user-images.githubusercontent.com/47839015/142660061-1887e66b-d056-426e-9fd4-6d7a5db0f3fc.png)


# Configuring relayEquipmentManager (REM)
REM can be easily configured through an interactive web interface.  This interface is designed to simplify the configuration of your controller and manage connections to applications that are used to trigger relays.

## Set the Board Type
The first thing you must do is identify the type of board you have.  This will allow REM to provide simple mapping between the GPIO pin layouts and the chip mapping for triggers you defined.  Once you have selected the correct board type, press the ```Save Settings``` button to commit your changes.

![image](https://user-images.githubusercontent.com/47839015/91075603-2fcd0380-e5f3-11ea-98ca-2ebf2141c7d0.png)

## Configure Connections
Connections are used to marry external programs to GPIO control on your Raspberry Pi or BeagleBone.  To configure a connection, press the ```+``` icon on the connections list.  This will open up a connection editor for creating the connection.

NOTE: As of this writing the only connection type that is complete is ```nodejs-PoolController```.  Once you have selected the Conn Type the screen will change, allowing you to enter the details for the connection.  For the connection to be valid you must provide the ```Name``` of the connection and the ```Server``` url.  If you are connecting to nodejs-PoolController you can simply click ```Find Server``` if SSDP is enabled on your PoolController.  This will find any running instances of njspc on your network.  Alternatively, you can enter the url manually in the fields provided.  Once you have completed defining your connection, press the ```Save``` button to commit it to your configuration.
![image](https://user-images.githubusercontent.com/47839015/91077347-c3073880-e5f5-11ea-8464-eb4c95be284b.png)

You may come back later to edit or delete the connection using the icons in the ```Connections``` list.

## Define Triggers
Once you have identified your board and defined your connections, you can begin matching GPIO pins to triggers from the source.  This process will take events that occur in the source application, then trigger the GPIO pins to power leds or relays.  To being defining triggers, select the ```GPIO - Pinouts``` tab at the top of the screen.  Once you do a picture of the GPIO header(s) will be displayed.

![image](https://user-images.githubusercontent.com/47839015/91077945-bfc07c80-e5f6-11ea-8443-f16fd99b6c21.png)![image](https://user-images.githubusercontent.com/47839015/91078043-e7174980-e5f6-11ea-8f5e-2929c010d799.png)

Headers displayed on this page are interactive in that when you click on one of the pins it will show its configuration to the right of the header.  See the documentation for your relay to determine which pins activate which relay.  For instance, on the Waveshare 3-relay hat, the pins that control the relay are pins 37, 38, and 39 for relays 1,2,and 3 respectively.



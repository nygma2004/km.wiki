# Integrating SmartThings Switch or Plug with Power Metering

This process assumes you have a SmartThings account and device(s) are registered in the SmartThings network. To create this integration I used a BlitzWolf BW-SHP15 zigbee plug with power metering, but any Zigbee/Matter/Z-Wave from other manufacturer should work.

First, create a new template device in the Packet Parser Integration. Go to `Settings` / `Hardware`, here either create a new `Packet Parser` interface or if it already exsists, select it. Click `Add From Template`, select `SmartThings Samsung` and select `SmartThings Switch-Plug with Power Metering`.

First, we need to create a new Bearer Token for the communication. Go to [https://account.smartthings.com/tokens](https://account.smartthings.com/tokens) and create a new personal access token (Click on Generate New Token). Give it a name, select Devices and click on Generate Token.
![image](https://github.com/nygma2004/km/assets/16757620/84b86937-6b41-4b54-961b-9fb15c4baf01)
Write down the token number, we will need it later. And don't share this token with anyone.

Now go to [https://my.smartthings.com/](https://my.smartthings.com/) find the device you want to integrate, and copy the Device ID from here:
![image](https://github.com/nygma2004/km/assets/16757620/f37bf5fd-7b78-4ff9-a65e-65bbde42b45a)

Now, go back to TapHome app, select the new Module that you added from the template and update the Token and the Device ID here:
![image](https://github.com/nygma2004/km/assets/16757620/6e3fca42-7239-4bf5-a697-37a45c3e8b1f)

Also on the top right conrner, click on the 3 dots and rename the Module to more meaningful name, as you would import this template for each smart device:
![image](https://github.com/nygma2004/km/assets/16757620/9eee37e3-a1cf-4bb2-9cad-6d20a0ba4afc)

Back on the module, scroll down to the 2 devices:
![image](https://github.com/nygma2004/km/assets/16757620/9b694154-0a82-41c9-a16b-184224949262)
Click on each of them, Click `Service Settings` on the next page and edit the Name, Zone Category, Device Type to match you setup.

This is all, now your device should work. If you have another smart device in the SmartThings networks you want to integrate, start the process again and import the same template again. The Token would be the same, but the Device ID would obviously different.

[![Integrate SmartThings in TapHome: learning about the packet parser integration](https://img.youtube.com/vi/a-oj0zTJxcE/0.jpg)](https://www.youtube.com/watch?v=a-oj0zTJxcE)

# Zigbee2MQTT Integration

In order to access Zigbee devices locally, I created a Zigbee2MQTT server that handles the Zigbee traffic and also runs a MQTT Broker to serve this information to TapHome. TapHome connects to this server using the packet parser communication.

Setting up the integration
- In the TapHome application select `Settings`/`Hardware` and click on `Add new interface`. Select `Packet Parser`.
- Next click on `Add Module`. My examples should be added to the built in Library under Zigbee2MQTT, but if not, you find the files here: 







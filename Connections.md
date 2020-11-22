# Setting up your ESP32

*5 GPIO ESP32 pins* have been defined for the *outputs*. The *outputs* are **Boolean: 1 or 0 (3.3V or 0V in voltage)**.

The default *ESP32 Outputs GPIOs* are:
* **Four for the step by step motor: Output/Relay 1 -> GPIO18  --  Output/Relay 2 -> GPIO18  --  Output/Relay 3 -> GPIO5  --  Output/Relay 4 -> GPIO17**
* **One for the water pump: peripherals/gpio WATER_PUMP -> GPIO23**

![ESP32 receiver Hardware connections](https://raw.githubusercontent.com/lukinias/iot_pet_feeder/main/images_and_videos/ESPReceiver.png)

**IMPORTANT:** The moment you start is when, ***for your safety, you should pay close attention to their electrical connections***. Whenever you are going to make changes to the connection make sure you have disconnected the AC connector, otherwise there may be a risk of electrocution. The following link from *Panasonic* company has safety tips when handling Relays. [Relays Cautions for Use - Panasonic](https://www3.panasonic.biz/ac/e/control/relay/cautions_use/index.jsp)

![](https://github.com/lukinias/iot_pet_feeder/blob/main/images_and_videos/ESPReceiver.png)

[Back to the wiki](https://github.com/lukinias/iot_pet_feeder/wiki)
# Welcome to the IOTA Pet Feeder wiki!
![IoT Pet Feeder](https://raw.githubusercontent.com/lukinias/iot_pet_feeder/main/images_and_videos/logo.png)

## Demo video
[IOTA Pet Feeder in action](https://www.youtube.com/watch?v=-DDvUMLApsM)

## Description
Esta proof of concept fue pensado para ser implementado en la vía pública y que la gente pague con iotas por comida y agua para sus mascotas.

This code will allow you to ***collect information/data from the Tangle (Streams Channel)*** that was or is being sent from a *sending device* and then ***decode the json data*** and *save it in variables*. This will allow the feeder to ***drop food and water***.

**Currently the code is optimized to work by requesting data to *Keepy*.** <https://github.com/iot2tangle/Keepy>

A simple example to illustrate the idea: *Your paying iotas to the feeder address, the iota_check_balance.py getting the updated balance and sends that data to Tangle, the feeder will reading that json data from tangle with the updated balance and then drop the food and water.*

## Software requirements

* [esp-idf 4.1](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/get-started/index.html#step-2-get-esp-idf) to build and flash the projects into ESP32 
* [Streams-http-gateway](https://github.com/iot2tangle/Streams-http-gateway) To create channels to upload our data on the tangle
* [keepy](https://github.com/iot2tangle/Keepy) to speed up the communication to and from the channel, the traffic light will get only the last 5 messages present on the tangle

Este es un pequeño script en python que controla el saldo del pet feeder y al detectar una actualización envía un json a la tangle para ser recuperado por el pet feeder.

### Edit the file config.json
The *config.json* file must be opened and modified, this file is in the directory *'iot_pet_feeder/iota_check_balance/'* of the repository.

This step is very important if you want to make a connection to the gateway. The *keepy_address* that will have the *I2T Keepy Host* running, the *device_id* you define here must be between the devices you set in on the *Gateway configuration file* and the *channel* is the feeder address to getting the updated balance. 
```
{
    "keepy_address":"http://YOUR_KEEPY_HOST:3002",
    "device_id":"ESP32-PETFEEDER",
    "channel":"XOWGPCTLGXHHEFQXJIAAXXRKDJBQYEYIFEDTTNJJOVGLFAWYDKCLTKJQBADZPYGMIPHTLMCTN9TM9LZICOIOQMQACW"
}
```

### Run the script IOTA check balance
```
cd iot_pet_feeder/iota_check_balance
python iota_check_balance.py
```

[Back to the wiki](https://github.com/lukinias/iot_pet_feeder/wiki)
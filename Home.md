Welcome to the *daikin2mqtt* wiki!

## Contents

* [Getting and Building *daikin2mqtt*](GetAndBuild)
* [Configuration](Configuration)
* [Running](Running)
* [MQTT Messages](MQTT_Messages)
  * [Topics](./MQTT_Messages.md#mqtt-topics)
  * [Payloads](./MQTT_Messages.md#mqtt-messages)
* [Front-Ends]()
  * [Node-Red]() 

## Overview of Program Operation

1. The configuration file is loaded
2. A connection to the MQTT broker is established
3. A Discovery is run to find Daikin inverters on the local network
4. A task is launched to monitor all on-line and configured inverters' controls and sensors
5. A task is launched to re-run Discovery at a used-configured interval
6. The program handles MQTT requests to control and monitor the inverters


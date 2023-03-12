This is a longer work in progress project where I am monitoring the charging of my EV with Node-Red:
- My EV has a single phase AC charger and I monitor the electricity usage using an Eastron SDM120 energy monitor
- I built a ESP8266 project to convert the Modbus data to MQTT which is processed in Node-Red: https://github.com/nygma2004/sdm1202mqtt
- Flow detects when the charging starts and stops (by monitoring the charge current)
- Calculates the charge time and the used kWh energy
- Accumulates the data for daily statistics
- Stores data in Influx DB bucket



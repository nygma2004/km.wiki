This page documents my setup process of my reComputer R1000 from Seeed Studio which will be used an an edge data collection device and reporting dashboard. The reComputer is a computer designed around the Raspberry PI compute board, (CM4 in my case) but it adds additional functions like a real time clock, backup power for safe shutdown, PCI-Express slots for NVMe M.2 drive and other expansion modules like Lora or Zigbee. The computer also has 2 Ethernet ports and 4 RS485 ports for serial/modbus communication. I choose this because of the NVMe expansion, so I can run my system from an NVMe drive instead of the build in eMMC storage and also have lot more space for the InfluxDB database.
I specifically got the R1035 model which has the highest memory 8GB CM4 compute board and 32GB eMMC storage. Later will not be used, as I will utilize the NVMe drive.

This setup will do the following:
- Setup NVMe to be the primary boot device
- Install Raspbian OS on the NVMe
- Install Node-Red
- Install Influxdb 2.x
- Install Grafana
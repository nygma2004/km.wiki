## 01: Basics

This page contains the links and examples shown in my "How Lora works with Shelly" videos. The basics video offers and introduction into what Lora communication is, and how it can be used with Shelly devices.

[![Video](https://img.youtube.com/vi/9-EN1_-cM40/0.jpg)](https://www.youtube.com/watch?v=9-EN1_-cM40)

## 02: Setup

The second episodes details the setup of the Shelly Lora Add-on module and discusses the Loda radio configuration basics.

[![Video](https://img.youtube.com/vi/9-EN1_-cM40/0.jpg)](https://www.youtube.com/watch?v=9-EN1_-cM40)

[Airtime Calculator](https://avbentem.github.io/airtime-calculator/ttn/eu868/5,12)

[Encryption Key Generator](https://generate-random.org/encryption-keys)

Basic text message sender example: [lora_send_msg](https://github.com/nygma2004/km/blob/main/shelly_lora_examples/lora_send_msg.js)

And the receiver script example: [lora_receive_msg](https://github.com/nygma2004/km/blob/main/shelly_lora_examples/lora_receive_msg.js)

## 03: Virtual button: opening car gate

This example uses a virtual component (virtual button) defined on the sender Shelly, and it triggers the remote Shelly over Lora to turn on a relay. This can be used to operate open a car gate/garage from the phone.

[![Video](https://img.youtube.com/vi/9-EN1_-cM40/0.jpg)](https://www.youtube.com/watch?v=9-EN1_-cM40)

Setup steps in summary:
- Create a virtual component (button type)
- Create a virtual group and add the component to the group.
- Expose the virtual group as a device, so it is easier to access it in the Shelly app
- Add the sender script to the sender device: [lora_virtual_button_sender](https://github.com/nygma2004/km/blob/main/shelly_lora_examples/lora_virtual_button_sender.js)
- Add the receiver script to the remove device: [lora_virtual_button_receiver](https://github.com/nygma2004/km/blob/main/shelly_lora_examples/lora_virtual_button_receiver.js)


This tutorial will show you how to install one of our University Humble Bundle Boxes. The Box contains a RAK831 LoRa Gateway Concentrator Module and a MAX-7Q GPS module running on top of a Raspberry Pi 3. The system is powered over Power over Ethernet so the system can be powered using a single cable.

<p align="center">
  <img src="https://github.com/OpenChirp/docs/blob/master/Box.jpg">
</p>

## Installation and Waterproofing
An important step for a long lasting installation is waterproofing. The bundle provides a IP66/NMEA 4X certified  polycarbonate waterproof case. Nonetheless the antenna and ethernet cable should be further isolated to prevent water damage. The below images show a proper application of the provided coaxial sealant to protect against moisture and corrosion.

<p align="center">
  <img src="https://github.com/OpenChirp/docs/blob/master/BoxSealTop.jpg">
  <img src="https://github.com/OpenChirp/docs/blob/master/BoxSealBottom.jpg">
</p>

## Create an OpenChirp Device and Generate the Device Token
Please follow the [Devices Tutorial](Devices) to create an OpenChirp Device and Generate a Device Token.
You will need the device **`id`**, **`endpoint`**, and the device **`token`** later for configuring the lora-gateway-bridge. Use the `LoRa Gateway Template` when making your device so you have all of the standard transducers. After you are done setting up your RPI, you will install a `LoRaWAN Gateway Service` which will take a **`gateway_ID`** that is generated from the software running on your PI.

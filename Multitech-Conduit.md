This tutorial will show you how to add a LoRa Gateway using a MultiTech Conduit (`MTCDT`) and a LoRa accessory board (`MTAC-LORA`).

## Prepare the Hardware
Before inserting the LoRa mCard the Operating System and software should be updated.

## Install the latest version of mLinux Operating System
Visit [Flashing mLinux Firmware](http://www.multitech.net/developer/software/mlinux/using-mlinux/flashing-mlinux-firmware-for-conduit/) for a detailed process on how to update your MultiTech Conduit to the most recent version. For this consider the pre-built images in the [Download Section](http://www.multitech.net/developer/downloads/) for your specific Hardware (`MTCDT`).
After updating the OS and PF shutdown the device and inser the mCard. Verify that the LoRa mCard was detected using the command: `mts-io-sysfs show lora/hw-version`

## Adjusting the Clock 
    # Setting the Time Zone, Date, and Time
    ln -fs /usr/share/zoneinfo/America/New_York /etc/localtime
    
    # Add local ntp servers to /etc/ntp.conf and restart the service
    #
    server 0.debian.pool.ntp.org iburst
    server 1.debian.pool.ntp.org iburst
    server 2.debian.pool.ntp.org iburst
    server 3.debian.pool.ntp.org iburst
    server new-parsley.srv.cs.cmu.edu  iburst
    server new-sage.srv.cs.cmu.edu     iburst
    server new-rosemary.srv.cs.cmu.edu iburst
    server coriander.srv.cs.cmu.edu    iburst
    server fennel.srv.cs.cmu.edu       iburst
    server paprika.srv.cs.cmu.edu      iburst
    
    # Restart the service
    /etc/init.d/ntpd restart

    # Check if the servers are used and if the time has been adjusted 
    ntpq -pn
    date

    # Update the hardware clock
    hwclock -u -w

## Packet Forwarder Configuration
After determining the HW of the LoRa mCard (`mts-io-sysfs show lora/hw-version`) the correspondent configuration file should be copied to the working directory and the lora-packet-forwarder started. Check the following link for [configuration examples](http://www.multitech.net/developer/software/lora/conduit-mlinux-convert-to-basic-packet-forwarder/).

    # Create the configuration folder
    mkdir /var/config/lora/

    # Copy the configuration file (in our case the MTAC-LORA-1.5 and US915 Region) 
    wget <link to text file> -O /var/config/lora/global_conf.json
    cp /opt/lora/local_conf.json /var/config/lora/
   
    # Get the device Device_ID from the lora EUI
    mts-io-sysfs show lora/eui | sed -e 's/://g'
  
    # Configure the /opt/lora/local_conf.json file an replace the gateway_ID
    {
     "gateway_conf": {
        "gateway_ID": "<WILL-BE-REPLACED-WITH-LORA-EUI>",
        "server_address": "localhost",
        "serv_port_up": 1700,
        "serv_port_down": 1700
        }
    }

    # Enable start-up on boot
    update-rc.d lora-packet-forwarder defaults 80 30

    # Edit /etc/default/lora-packet-forwarder:
    ENABLED = "yes"
    
    # Enable logging (/etc/init.d/lora-packet-forwarder)
    # change "exec $pkt_fwd" to "exec $pkt_fwd > $pkt_fwd_log 2>&1" on line 126


    # Start packet forwarder using this command
    /etc/init.d/lora-packet-forwarder start

    # Check if the process is running
    ps -faux | grep lora


## Install the LoRa Gateway Bridge
Download the latest release of the precompiled LoRa Gateway Bridge Binary (`lora-gateway-bridge_x.x.x_linux_arm.tar.gz`) from the [loraserver.io website](https://docs.loraserver.io/lora-gateway-bridge/overview/downloads/) into the `/opt/lora/` folder. Decompress it (`tar -xf lora-gateway-bridge_*_linux_arm.tar.gz`) and delete the compressed file. Configuration [examples](https://gist.github.com/ABalanuta/cb11dab8af0056a6d9225e8d69a2b993).
    
    # Create and complete the default configuration file
    nano /etc/default/lora-gateway-bridge

    # Create init file and enable boot at startup
    nano /etc/init.d/lora-gateway-bridge
    chmod +x /etc/init.d/lora-gateway-bridge
    update-rc.d lora-gateway-bridge defaults
    /etc/init.d/lora-gateway-bridge start

    # If error occurs verify if the init file was correctly copied,
    # 'newline symbols' may have been introduced

    # Check if the process is running
    ps -faux | grep lora

    # Check process log in /var/log/*

## Other Configurations
    # Configure Logrotate to delete old lora-gateway-bridge logs
    echo "/var/log/lora-gateway-bridge.log {
        size 512k
        rotate 4
        compress
        copytruncate
        missingok
    }" > /etc/logrotate.d/lora-gateway-bridge.conf
   

    # Stop and remove unused Services
    /etc/init.d/mosquitto stop
    update-rc.d -f mosquitto remove
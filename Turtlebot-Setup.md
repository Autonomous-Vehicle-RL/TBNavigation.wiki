# Turtlebot Setup
## List of steps
1. Turtlebot Assembly
2. Setup Raspberry Pi or blabla
3. Connect Raspberry Pi to wifi network

### 1. Turtlebot Assembly
Lorem Ipsum blabla

### 2. Setup Raspberry Pi or blabla
Lorem Ipsum blabla

### 3. Connect Raspberry Pi to wifi network
**Connect to WPA-EAP wifi**
To connect the Raspberry Pi to WPA-EAP secure network (e.g. MWireless), follow the steps below.
1. Download .cert file, and transfer it to Raspberry Pi through USB. Secure the file location.
2. In terminal, type `wpa_cli`
3. type `scan`
4. type `scan_results`, and confirm that your target wifi is available.
5. type `add_network`, remember the new network id.
6. type `set_network [network_id_from_step5] [key] [value]` to setup the following options.
   for example, `set_network 0 ssid "MWireless"`
   * ssid="MWireless"
   * scan_ssid=1
   * key_mgmt=WPA-EAP
   * eap=PEAP
   * identity="your_id"
   * password="your_password"
   * ca_cert="file_location_from_step1"
   * phase1="peapver=0"
   * phase2="auth=MSCHAPV2"
7. type `save_config`
8. reboot the Raspberry Pi, and confirm the wifi connection.
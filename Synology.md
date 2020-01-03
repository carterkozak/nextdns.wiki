1. Enable SSH in `Control Panel` -> `Terminal & SNMP` -> `Enable SSH service`
2. Connect to the Synology using SSH
3. Run the following command: `sh -c 'sh -c "$(curl -sL https://nextdns.io/install)"'`
4. Follow the instructions
5. Configure your router DHCP to point DNS to the IP of your Synology \
   *Note: it is also a good idea to set a static IP for your Synology*
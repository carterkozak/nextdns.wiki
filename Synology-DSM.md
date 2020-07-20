# Install

1. Enable SSH in `Control Panel` -> `Terminal & SNMP` -> `Enable SSH service`
2. Connect to the Synology using SSH
3. Run the following command: `sh -c "$(curl -sL https://nextdns.io/install)"`
4. Follow the instructions
5. Configure your router DHCP to point DNS to the IP of your Synology \
   *Note: it is also a good idea to set a static IP for your Synology*

# Upgrade

To upgrade to the last version, simply re-run the installer. If a new version is available, the upgrade action will added to the list of possible actions.

# Troubleshooting

If the installation fail, please the installer in debug mode and contact us at team@nextdns.io with the transcript of the installation:

```
DEBUG=1 sh -c "$(curl -sL https://nextdns.io/install)"
```

Install instructions for Unifi Dream Machine (UDM) standard and pro routers.

# Install

Enable SSH:

* Go to your [unifi admin interface](https://setup.ui.com) and select your device \
  (not the controller settings, but the Dream Machine settings)
* Click on "Settings" at the bottom of the page
* Go to the "Advanced" section on the left pan
* Enable SSH
* Set a SSH password

Connect to your router using `ssh root@setup.ui.com` with the password you configured.

Run the following command and follow the instructions:

```
sh -c 'sh -c "$(curl -sL https://nextdns.io/install)"'
```

*Note: Queries from the UDM itself won’t be routed to NextDNS nor encrypted due to current system limitation. All traffic from other devices on then network will.*

# Upgrade

To upgrade to the last version, simply re-run the installer above. If a new version is available, the upgrade action will added to the list of possible actions.

# Uninstall

To uninstall, re-run the installer above and select "Remove" in the menu.

# Troubleshooting

If the installation fail, please the installer in debug mode and contact us at team@nextdns.io with the transcript of the installation:

```
sh -c 'DEBUG=1 sh -c "$(curl -sL https://nextdns.io/install)"'
```
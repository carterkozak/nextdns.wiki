# All versions

## Install

1. Enable SSH access to the router via the GUI in System -> Administration
2. Connect to the router using SSH
3. Install curl: `opkg update && opkg install curl`
4. Execute: `sh -c "$(curl -sL https://nextdns.io/install)"`
5. Follow the instructions

## Upgrade

To upgrade to the last version, simply re-run the installer. If a new version is available, the upgrade action will added to the list of possible actions.

## Troubleshooting

If the installation fail, please the installer in debug mode and contact us at team@nextdns.io with the transcript of the installation:

```
DEBUG=1 sh -c "$(curl -sL https://nextdns.io/install)"
```

# Version 19.07.01-rc2+

1. Go to System -> Software
2. Click the "Update lists" button
3. Enter "luci-app-nextdns" in the "Download and install package" field and click "OK"
4. Go to Services -> NextDNS and configure NextDNS

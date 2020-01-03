## All versions

1. Enable SSH access to the router via the GUI in System -> Administration
2. Connect to the router using SSH
3. Execute: `sh -c 'sh -c "$(curl -sL https://nextdns.io/install)"'`
4. Follow the instructions

## Version 19.07.01-rc2+

1. Go to System -> Software
2. Click the "Update lists" button
3. Enter "luci-app-nextdns" in the "Download and install package" field and click "OK"
4. Go to Services -> NextDNS and configure NextDNS

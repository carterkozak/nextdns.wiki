# Using Installer

## Install

1. Make sure curl is installed by running `sudo apt-get install curl`
2. Run the following command: `sh -c "$(curl -sL https://nextdns.io/install)"`
3. Follow the instructions.

## Upgrade

Upgrades are handled by your distribution package manager.

## Troubleshooting

If the installation fail, please the installer in debug mode and contact us at team@nextdns.io with the transcript of the installation:

```
DEBUG=1 sh -c "$(curl -sL https://nextdns.io/install)"
```

# Manual Install

1. Install the binary:
```
wget -qO - https://nextdns.io/repo.gpg | sudo apt-key add -
echo "deb https://nextdns.io/repo/deb stable main" | sudo tee /etc/apt/sources.list.d/nextdns.list
sudo apt install apt-transport-https # only necessary on Debian
sudo apt update
sudo apt install nextdns
```
2. Configure it:

For a workstation:
```
sudo nextdns install \
  -config <your config id> \
  -report-client-info \
  -auto-activate
```
For a router/server:
```
sudo nextdns install \
  -config <your config id> \
  -report-client-info \
  -setup-router
```
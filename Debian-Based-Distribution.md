## Using Installer

1. Run the following command: `sh -c 'sh -c "$(curl -sL https://nextdns.io/install)"'`
2. Follow the instructions.

## Manual Install

```
wget -qO - https://nextdns.io/repo.gpg | sudo apt-key add -
echo "deb https://nextdns.io/repo/deb stable main" | sudo tee /etc/apt/sources.list.d/nextdns.list
sudo apt install apt-transport-https # only necessary on Debian
sudo apt update
sudo apt install nextdns
```
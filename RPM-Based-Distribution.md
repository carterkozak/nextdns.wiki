## Using Installer

1. Run the following command: `sh -c 'sh -c "$(curl -sL https://nextdns.io/install)"'`
2. Follow the instructions.

## Manual Install

1. Install the binary
```
sudo curl -s https://nextdns.io/yum.repo -o /etc/yum.repos.d/nextdns.repo
sudo yum install -y nextdns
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
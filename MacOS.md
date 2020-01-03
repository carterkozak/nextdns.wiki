## Using Installer

1. Run the following command: `sh -c 'sh -c "$(curl -sL https://nextdns.io/install)"'`
2. Follow the instructions.

## Manual Install

1. Install the binary
```
brew install nextdns/tap/nextdns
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

## Official App

1. Install our official app from the Mac App Store → https://apps.apple.com/app/nextdns/id1464122853.
2. In the app menu, click on `Preferences…` then enter your configuration ID as `Custom config`.
3. In the app menu, click `Connect`.

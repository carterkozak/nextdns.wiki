The NextDNS DoH proxy can be used with other DoH providers by using the
forwarder parameter with no condition:

```
sudo nextdns install \
    -listen :53 \
    -forwarder https://1.1.1.1/dns-query
```
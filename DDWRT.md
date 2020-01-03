1. Enable JFFS if not done already
    1. On the router web page click on Administration.
    2. Scroll down until you see JFFS2 Support section.
    3. Click Enable JFFS.
    4. Click Save.
    5. Wait couple seconds, then click Apply.
    6. Wait again. Go back to the Enable JFFS section, and enable Clean JFFS.
    7. Do not click Save. Click Apply instead.
    8. Wait till you get the web-GUI back, then disable Clean JFFS again.
    9. Click Save.
2. Connect to SSH
3. Enter:
```
sh -c 'sh -c "$(curl -sL https://nextdns.io/install)"'
```

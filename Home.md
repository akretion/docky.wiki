# FAQ / Troubleshooting

#### Link provided by docky reach to Welcome nginx page instead odoo

- try `https://myservice.myproject.com` instead of `http://myservice.myproject.com` : see https://github.com/akretion/docky/issues/109

#### Unreachable domain (myproject.dy) in Ubuntu 18.04

If `ping myproject.dy` doesn't reach, it's probably because of dnsmasq trouble. In this case:

- edit `/etc/systemd/resolved.conf` and setting `"DNSStubListener=no"`
- restart `systemctl restart systemd-resolved`
- apply these [settings](https://askubuntu.com/questions/1029882/how-can-i-set-up-local-wildcard-127-0-0-1-domain-resolution-on-18-04) replacing the first line below by the 2nd : 
  - `echo 'address=/.example.com/127.0.0.1' | sudo tee /etc/NetworkManager/dnsmasq.d/example.com-wildcard.conf` 
  - `echo 'address=/.dy/172.30.0.2' | sudo tee /etc/NetworkManager/dnsmasq.d/dy-wildcard.conf`
- normally it works now
- after reboot, you problably need to execute `sudo systemctl disable systemd-resolved` and 
`sudo systemctl stop systemd-resolved` to ensure work it correctly TODO: find an happy end
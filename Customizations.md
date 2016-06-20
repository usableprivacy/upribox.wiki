# Network
## static network configuration
Connect to your upribox via ssh and create a **interfaces.fact** file in the _/etc/ansible/facts.d_ directory. The following interfaces configuration, will set the upribox to use a static IP configuration:
```
{
    "general": {
        "mode": "static"
    },
    "static": {
        "ip": "10.203.95.160",
        "netmask": "255.255.255.0",
        "gateway": "10.203.95.254",
        "dns": "10.203.50.233 10.203.95.250"
    }
}
```
Make sure to adapt the _ip_,_netmask_,_gateway_, and _dns_ values to reflect your setup. Once you created the interfaces.fact file, run `sudo upri-config.py restart_network` to configure the network device and finally `sudo reboot` to start the upribox with the static IP setup.
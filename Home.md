In this guide we will install the package sing box on ImmortalWrt as a stable  23.05.0-rc3 
Recommended router at least 128 MB RAM ( 256 preferably ) and a memory of more than 16 MB, the way to install sing-box in RAM ( is suitable for devices with a small amount of ROM < 16 Mb ) will also be described.

[Sing-Box](https://sing-box.sagernet.org) —— is a free and open-source proxy platform that allows users to bypass internet censorship and access blocked websites. It is an alternative to V2ray and XRAY. It can be used with various V2Ray clients on platforms such as Windows, macOS, Linux, Android, and iOS.

In addition to supporting Shadowsocks, Trojan, Vless, and Socks protocols, it also supports new protocols such as ShadowTLS, Hysteria, and NaiveProxy.

The manual will include:

1. Setting sing-box

For the ImmortalWrt version 23.05.0-rc3 , You must enter the following commands:

Update the list of packages:
````
 opkg update
````
Next, we install the necessary for work sing box kernel modules and compatibility package with iptables:
````
 opkg install kmod-inet-diag kmod-netlink-diag kmod-tun iptables-nft
````
We are waiting for the installation to complete, the packages occupied about 1MB of memory.

Next, go to the installation sing box
````
 opkg install sing-box
````
The package takes about 10MB, so it cannot be installed on devices with 16 MB of ROM without additional manipulations.
If the package is successfully installed, we proceed to configure the connection.

2. Configuring sing-box for Shadowtls+Shadowsocks

Next, go to the configuration file, by default this /etc/sing-box/config.json, but available when installed /etc/sing-box/config.json.example

`/etc/sing-box/config.json` need to create yourself.

Example config.json:

 > [config.json.example](https://github.com/rezconf/Sing-box/blob/main/config.json)

Configuration writes in log /tmp/sing-box.log warnings and errors, raises stocks proxy on port 1080, raises the tunnel tun0 using kmod-tun, parameter "auto_route": true defines shadows as the default route, replace the value with false if this is not required.

Next, check the configuration performance:
````
 sing-box check -c /etc/sing-box/config.json
````

If everything is correct, the team will not make mistakes.

Next, we check the work of proxy:
````
 sing-box run -c /etc/sing-box/config.json
````
If parameter "`auto_route`": true then the performance can be checked by opening any site that defines your IP, or in a parallel tab we run the command:
````
 wget -qO- http://ipecho.net/plain | xargs echo
````

If everything works, the team will issue an IP of your proxy.

If "**auto_route**": false, add a route to check the connection and start checking:
````
 ip route add 34.160.111.0/24 dev tun0
````
````
 wget -qO- http://ipecho.net/plain | xargs echo
````
Then the route can be removed:
````
 ip route del 34.160.111.0/24
````
If everything worked, we can add sing box to start the start, for this we enter the commands:
````
/etc/init.d/sing-box enable
````
````
/etc/init.d/sing-box start
````



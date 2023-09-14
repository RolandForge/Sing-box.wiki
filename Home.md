In this guide we will install the package sing box on ImmortalWrt as a stable  23.05.0-rc3 
Recommended router at least 128 MB RAM ( 256 preferably ) and a memory of more than 16 MB, the way to install sing-box in RAM ( is suitable for devices with a small amount of ROM < 16 Mb ) will also be described.

[Sing-Box](https://sing-box.sagernet.org) —— is a free and open-source proxy platform that allows users to bypass internet censorship and access blocked websites. It is an alternative to V2ray and XRAY. It can be used with various V2Ray clients on platforms such as Windows, macOS, Linux, Android, and iOS.

In addition to supporting Shadowsocks, Trojan, Vless, and Socks protocols, it also supports new protocols such as ShadowTLS, Hysteria, and NaiveProxy.

The manual will include:

1. Setting sing-box

For the ImmortalWrt version 23.05.0-rc3 , You must enter the following commands:

Update the list of packages:

> opkg update

Next, we install the necessary for work sing box kernel modules and compatibility package with iptables:

> opkg install kmod-inet-diag kmod-netlink-diag kmod-tun iptables-nft







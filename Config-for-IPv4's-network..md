Currently, the default tun initialize script is just only work for IPv6 over IPv4 network. So if you want to config for IPv4 over IPv4, you need to change this script.

To get this work, there two issue need to avoid:
### you should avoid the packet is generate by tun device then route to itself, otherwise you get infinite loop, the packet's ttl will dec to zero and drop.

### should route other packet which you want to this tun devices. for example, we want google's ip 216.58.221.0/24 route by this tun device. (socks0 is the tun device create by tun2socks)

```
ip -4 route add 216.58.221.0/24 dev socks0
```

and so on

### what we need to do if we want all packet route by this tun device beside the package generate by tun device.
you can do it just like this:
```
ip -4 route add <your_vps_ip> via <your_gateway_if_needed> dev <your_physical_network_device> 
ip -4 route add default via socks0
```

you can also do it use iptables
```
iptables -t mangle -N TOY2VPN
iptables -t mangle -F TOY2VPN
iptables -t mangle -A TOY2VPN -d 0.0.0.0/8 -j RETURN
iptables -t mangle -A TOY2VPN -d 127.0.0.0/8 -j RETURN
iptables -t mangle -A TOY2VPN -d 169.254.0.0/16 -j RETURN
iptables -t mangle -A TOY2VPN -d 224.0.0.0/4 -j RETURN
iptables -t mangle -A TOY2VPN -d 240.0.0.0/4 -j RETURN

iptables -t mangle -A TOY2VPN -d 10.0.0.0/8 -j RETURN
iptables -t mangle -A TOY2VPN -d 172.16.0.0/12 -j RETURN
iptables -t mangle -A TOY2VPN -d 192.168.0.0/16 -j RETURN
iptables -t mangle -A TOY2VPN -d <your_vps_ip> -j RETURN # skip your vps
iptables -t mangle -A TOY2VPN -p tcp -j MARK --set-mark 0x30

iptables -F OUTPUT -t mangle
# for host, here 5678 is your vps tcp relay listen port
iptables -A OUTPUT -t mangle -p tcp ! --dport 5678  -j TOYVPN 
# use for route other host's packet
iptables -A PREROUTING -t mangle -p tcp  ! --dport 5678 -j TOYVPN

tun_dev=socks0

sysctl -w net.ipv4.conf.all.rp_filter=0;
sysctl -w net.ipv4.conf.${tun_dev}.rp_filter=0;

sysctl -w net.ipv6.conf.all.forwarding=1
sysctl -w net.ipv6.conf.default.forwarding=1

ip route flush table 30
ip route add 10.3.0.0/24 dev ${tun_dev} table 30 scope link
ip route add default dev ${tun_dev} table 30
ip rule add fwmark 0x30 table 30 pref 999
```



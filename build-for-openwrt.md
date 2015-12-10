### First, you need to prepare openwrt build environment, download sdk or other way.
for example, we can download OpenWrt-SDK-ar71xx-for-linux-x86_64-gcc-4.8-linaro_uClibc-0.9.33.2.tar.bz2 and extract to HOME directory. 

### Then, please use git clone to get the code from github.

```
$ cd ~/OpenWrt-SDK-ar71xx-for-linux-x86_64-gcc-4.8-linaro_uClibc-0.9.33.2/package
$ git clone https://github.com/pagxir/toy2vpn.git
```

### now, all necessary is all done. we just need to rename the file in toy2vpn/Makefile.openwrt to toy2vpn/Makefile

```
$ mv toy2vpn/Makefile.openwrt toy2vpn/Makefile
```

### start build now

```
$ cd ~/OpenWrt-SDK-ar71xx-for-linux-x86_64-gcc-4.8-linaro_uClibc-0.9.33.2
$ make package/toy2vpn/compile V=99
```

after finish we can get the file tun2socks, now just copy it to your openwrt system, and run it
`./tun2socks -s ./tun2socks_ifup.socks0 10.3.0.1:8000 `

NOTICE: your socks5 server should be listen on 10.3.0.1:8000

### if you use an shadowsocks (python version), need to patch it as follow:

http://www.etherss.com/support/index.php/topic/show/11
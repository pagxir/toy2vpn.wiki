### First, you need to prepare openwrt build environment, download sdk or other way.
for example, we can download OpenWrt-SDK-ar71xx-for-Linux-i686-gcc-4.3.3+cs_uClibc-0.9.30.1 and extract to HOME directory.

### Then, please use git clone to get the code from github.
cd ~/OpenWrt-SDK-ar71xx-for-Linux-i686-gcc-4.3.3+cs_uClibc-0.9.30.1/package
git clone https://github.com/pagxir/toy2vpn.git

### now, all necessary is all done. we just need to rename the file in toy2vpn/Makefile.openwrt to toy2vpn/Makefile
mv toy2vpn/Makefile.openwrt toy2vpn/Makefile

### start build now
cd ~/OpenWrt-SDK-ar71xx-for-Linux-i686-gcc-4.3.3+cs_uClibc-0.9.30.1
make package/toy2vpn/compile V=99

after finish we can get the file tun2socks, now just copy it to your openwrt system, and run it
./tun2socks -s ./tun2socks_ifup.socks0 10.3.0.1:8000 # your socks5 server should be listen on 10.3.0.1:8000

### if you use an shadowsocks (python version), need to patch it as follow:

`--- tcprelay.py 2015-09-29 09:58:26.036657887 +0000`
`+++ tcprelay.py_bak     2015-09-29 09:57:54.649312567 +0000`
`@@ -414,6 +414,9 @@`
`             # TODO check auth method`
`             self._write_to_sock(b'\x05\00', self._local_sock)`
`             self._stage = STAGE_ADDR`
`+            dlen = ord(data[1]) + 2`
`+            if (dlen < len(data)):`
`+                self._handle_stage_addr(data[dlen:])`
`             return`
`         elif self._stage == STAGE_CONNECTING:`
`             self._handle_stage_connecting(data)`

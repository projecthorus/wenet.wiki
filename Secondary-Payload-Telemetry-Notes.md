These notes are to help set up a multiple-payload Wenet system, where a 'primary' Wenet payload multiplexed packets from 'secondary' payloads into the main RF downlink.

## Wifi AP Setup
I used this guide to setup a Pi Zero W to be a Wifi AP:
https://github.com/SurferTim/documentation/blob/6bc583965254fa292a470990c40b145f553f6b34/configuration/wireless/access-point.md


## SHSSP 2019 Pi Setup Notes
A few notes to remind myself what I had to change to set up the SHSSP Wifi-enabled master payload. These changes are in relation to the WiFi AP setup guide linked above.

### /boot/config.txt
Added:
```
dtoverlay=pi3-disable-bt
dtparam=watchdog=on
```

### /etc/dhcpcd.conf
```
<at bottom of file>
interface wlan0
    static ip_address=192.168.1.1/24
```

### /etc/hostapd/hostapd.conf
```
interface=wlan0
driver=nl80211
ssid=SHSSP-SkyFi
hw_mode=g
channel=3
wmm_enabled=0
macaddr_acl=0
auth_algs=1
ignore_broadcast_ssid=0
wpa=2
wpa_passphrase=<passphrase here>
wpa_key_mgmt=WPA-PSK
wpa_pairwise=TKIP
rsn_pairwise=CCMP
```
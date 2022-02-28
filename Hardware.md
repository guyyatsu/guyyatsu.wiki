# Hardware

## WiFi Hotplug
[Adapted](https://www.diyhobi.com/share-raspberry-pi-wifi-internet-ethernet/) for scripting.
```
NetworkInterfaces=/etc/network/interfaces
DhcpcdConf=/etc/dhcpcd.conf
DnsMasq=/etc/dnsmasq.conf

echo 'denyinterfaces eth0' >> $DhcpcdConf
echo 'auto eth0' >> $NetworkInterfaces
echo 'allow-hotplug eth0' >> $NetworkInterfaces
echo 'iface eth0 inet static' >> $NetworkInterfaces
echo '    address 192.168.1.1' >> $NetworkInterfaces
echo '    netmask 255.255.255.0' >> $NetworkInterfaces
echo '    network 192.168.1.0' >> $NetworkInterfaces
echo '    broadcast 192.168.1.255' >> $NetworkInterfaces

mv $DnsMasq /etc/dnsmasq.conf.orig

echo 'interface=eth0' >> $DnsMasq
echo 'listen-address=192.168.1.1 >> $DnsMasq
echo 'dhcp-range=192.168.1.50,192.168.1.100,12h' >> $DnsMasq
echo 'server=8.8.8.8' >> $DnsMasq
echo 'bind-interfaces' >> $DnsMasq
echo 'domain-needed' >> $DnsMasq
echo 'bogus-priv' >> $DnsMasq

echo >> $NetworkInterfaces
echo 'auto wlan0' >> $NetworkInterfaces
echo 'allow-hotplug wlan0' >> $NetworkInterfaces
echo 'iface wlan0 inet manual' >> $NetworkInterfaces
echo 'wpa-conf /etc/wpa_supplicant/wpa_supplicant.conf' >> $NetworkInterfaces
```
Here, we've reached a point where all we have to do is connect to a wifi network using wpa supplicant using the following script.
```
SSID=$1
PASSWORD=$2

wpa_supplicant=/etc/wpa_supplicant/wpa_supplicant.conf

echo "ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev" >> /etc/wpa_supplicant/wpa_supplicant.conf
echo "update_config=1" >> $wpa_supplicant
echo "country=US" >> $wpa_supplicant
echo "network={" >> $wpa_Supplicant
echo "        ssid=\"$SSID\"" >> $wpa_supplicant
echo "        psk=\"$PASSWORD\"" >> $wpa_supplicant
echo "        key_mgmt=WPA-PSK" >> $wpa_supplicant
echo "}" >> $wpa_supplicant
```
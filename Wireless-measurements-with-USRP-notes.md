# Wireless measurements with USRP notes

## Capture packet with USRP

  - HW config
    
      - Tx equipment: TP-Link AC1750 V4 (US), openwrt, txpower 23.00 dBm
      - RX equipment: USRP B210
      - B210 connected directly to antenna input/output using SMA cable
        with 20dB attenuator and RP-SMA to SMA adapter.
      - RX USRP config: gain 0dB, freq 5240e6 (channel 48)

Output file: [Beacon_5240MHz_25Msps_c64.iq.7z](files/beacon_5240MHz_25Msps_c64.iq.7z "Beacon_5240MHz_25Msps_c64.iq.7z") (the packet was cut from a file of 2 seconds using numpy and pylab)


## Send packet with USRP

Inyecting beacon\_5240MHz\_c64.iq packet.

Flowgraph from file to USRP sink. 60dB gain, 20dB external attenuator,
using cable to antenna input.

Running aircrack-ng in OpenWRT:

\# iw phy phy0 interface add mon0 type monitor \# ifconfig mon0 up \#
ifconfig wlan0 down

### Receiving with AC1750

\# airodump-ng -c 48 mon0

> CH 48 \]\[ Elapsed: 2 mins \]\[ 2018-11-28 11:00
> 
> BSSID PWR RXQ Beacons \#Data, \#/s CH MB ENC CIPHER AUTH ESSID
> 
> 50:C7:BF:F9:1D:BF -51 100 22521 0 0 48 54e WPA2 CCMP PSK
> calle13enel115
> 
> BSSID STATION PWR Rate Lost Frames Probe

All 3 antennas measure between -51 to -52.

### Receiving with LibreRouter phase2 (SN 003)

Rx into SMA (not to the UFL connector).
Using openwrt default config:

\# ifconfig wlan0 down \# ifconfig wlan1 down \# ifconfig wlan2 down

\# iw phy phy2 interface add mon0 type monitor \# ifconfig mon0 up

\# airodump-ng -c 48 mon0

> CH 48 \]\[ Elapsed: 3 mins \]\[ 2018-08-16 08:14
> 
> BSSID PWR RXQ Beacons \#Data, \#/s CH MB ENC CIPHER AUTH ESSID
> 
> 50:C7:BF:F9:1D:BF -48 100 21401 0 0 48 54e WPA2 CCMP PSK
> calle13enel115
> 
> BSSID STATION PWR Rate Lost Frames Probe

Both antennas of phy2 measure -48 to -49 dB. Both antennas of phy1
measure -50 to -51 dB.

## Sensitivity

### LibreRouter

Tx with USRP using slider to control the TX gain. Movin the gain until
losing some packets

  - phy2: gain 26dB+-1. airodump-ng reports between -82 +-1 PWR in both
    antennas.
  - phy1: gain 23dB+-1. airodump-ng reports between -83 +-1 PWR in both
    antennas.

### TP-Link AC1750

> CH 48 \]\[ Elapsed: 1 min \]\[ 2018-11-22 17:49 BSSID PWR RXQ Beacons
> \#Data, \#/s CH MB ENC CIPHER AUTH ESSID
> 
> 50:C7:BF:F9:1D:BF -85 0 15221 0 0 48 54e WPA2 CCMP PSK calle13enel115

  - gain 24+-1dB airodump-ng reports -85+-1dB

### 2.4GHz test

Same beacon packet but tx at 2412MHz.

  - TP-Link AC1750, gain 20+-1dB airodump reports -85 +-2
  - LibreRouter: gain 19dB+-2 dB, airodump reports -86dB+-2 in both
    antennas.
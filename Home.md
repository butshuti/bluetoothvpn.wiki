# Summary
A Bluetooth-based VPN application for Android.
 
 BluetoothVPN allows multi-hop connectivity between Android devices using P2P routing. It can be used for group messaging and sensor data collection when the deployment scenario requires capabilities that a simple piconet cannot support: an arbitrary number of inter-connected peers in the network (up to 20 devices in transitive proximity), and a wider range (when peers are spread as relays over a large coverage area).

## Samples
![bluetoothvpn_home_small.png](https://bitbucket.org/repo/x8ELkxj/images/2484036129-bluetoothvpn_home_small.png)
![bluetoothvpn_menu_small.png](https://bitbucket.org/repo/x8ELkxj/images/4232983855-bluetoothvpn_menu_small.png)
![bluetoothvpn_reachability_test_small.png](https://bitbucket.org/repo/x8ELkxj/images/3239068821-bluetoothvpn_reachability_test_small.png)
![bluetoothvpn_ping_results_small.png](https://bitbucket.org/repo/x8ELkxj/images/2201839970-bluetoothvpn_ping_results_small.png)

## Configurations
![bluetoothvpn_settings_small.png](https://bitbucket.org/repo/x8ELkxj/images/3913054334-bluetoothvpn_settings_small.png)
![bluetoothvpn_peers_small.png](https://bitbucket.org/repo/x8ELkxj/images/1547322799-bluetoothvpn_peers_small.png)

## Example Network Layout
![vpn.png](https://bitbucket.org/repo/x8ELkxj/images/2052211435-vpn.png)

## Issues
1. The measurement for the number of hops in the ICMP reachability test does not take into account traversed peers in the VPN. Therefore if traffic does not exit the VPN, the number of hops will be recorded as 1. That is because the peers do not alter the forwarded datagram (and therefore do not decrement its RTT).
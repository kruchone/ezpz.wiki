Players connect to the server over UDP. This page covers the ports, the Windows Firewall rules ezpz adds, and router port forwarding.

## Ports

| Port | Protocol | Used by | Forward on router? |
|---|---|---|---|
| **16261** (`DefaultPort`) | UDP | Players connecting | Yes, for internet players |
| **16262** (`UDPPort`) | UDP | Players connecting | Yes, for internet players |
| **27015** (`RCONPort`) | TCP | ezpz controlling a server it didn't start | No |
| Metrics port (random) | TCP | ezpz reading live stats | No |

The game ports can be changed on [Configure](Configure); forward whatever you set.

## Windows Firewall

**Set up Windows Firewall** on [Setup](Setup) adds two rules, after one Windows permission prompt:

1. **Allow** inbound UDP on the game ports, so players can connect.
2. **Block** inbound TCP to the server's `java.exe` from other machines. Players only use UDP; the server's TCP listeners (RCON and the metrics server) are meant for this PC only.

Without these, Windows asks the first time the server starts and may leave the TCP ports open to your network.

## Playing on your home network

Players on the same network join with this PC's local address and the game port, as shown on [Home](Home-Page), for example `192.168.1.10:16261`. Nothing else is needed.

## Playing over the internet

1. Find this PC's local IP (on Home).
2. In your router's settings, forward **UDP 16261 and 16262** to that local IP. Look for "Port forwarding", "Virtual server" or "NAT". Every router is different; search for your model if it's unclear.
3. Find your public IP with **Show my public IP** on Setup.
4. Players join with your public IP and port 16261.

Give the server PC a fixed local IP (a DHCP reservation in the router), or the forwarding breaks when its address changes.

If it still doesn't work:
- Check that the server is **Running** on Home.
- Check that the forwarded ports match the ones on Configure.
- Check whether your internet provider uses CGNAT, which makes incoming connections impossible without help from the provider.

# WireGuard between two Linux machines

This guide joins a public Fedora server and an Arch desktop at home. All names, addresses and keys here are placeholders. Replace vpn.example.org with your server's name, and 10.99.0 with the first three parts of your own private network. Never commit a private key or a finished wg0.conf to this repository.

The server is 10.99.0.1. The desktop is 10.99.0.2. The desktop starts the connection, so only the server needs an open port.

## Step 1: Install the tools

On the server (Fedora):

```
sudo dnf install wireguard-tools
```

On the desktop (Arch):

```
sudo pacman -S wireguard-tools
```

## Step 2: Make keys on both machines

Run this on each machine, and stay in the root shell for the next step.

```
sudo -i
umask 077
mkdir -p /etc/wireguard
cd /etc/wireguard
wg genkey > wg0.key
wg pubkey < wg0.key > wg0.pub
cat wg0.pub
```

Copy each public key to the other machine. The private key, wg0.key, never leaves its machine.

## Step 3: Write the server config

Put the desktop's public key in the first line.

```
PEER_PUB='DESKTOP_PUBLIC_KEY'
cat > wg0.conf <<EOF
[Interface]
Address = 10.99.0.1/24
ListenPort = 51820
PrivateKey = $(cat wg0.key)

# desktop
[Peer]
PublicKey = $PEER_PUB
AllowedIPs = 10.99.0.2/32
EOF
```

## Step 4: Write the desktop config

Put the server's public key in the first line.

```
PEER_PUB='SERVER_PUBLIC_KEY'
cat > wg0.conf <<EOF
[Interface]
Address = 10.99.0.2/24
ListenPort = 51820
PrivateKey = $(cat wg0.key)

# server
[Peer]
PublicKey = $PEER_PUB
Endpoint = vpn.example.org:51820
AllowedIPs = 10.99.0.1/32
PersistentKeepalive = 25
EOF
```

## Step 5: Open the port on the server

```
firewall-cmd --permanent --add-port=51820/udp
firewall-cmd --reload
restorecon -Rv /etc/wireguard
```

If the hosting provider has its own firewall, allow inbound UDP 51820 there too, for IPv4 and IPv6.

## Step 6: Start it, server first

```
systemctl enable --now wg-quick@wg0
```

## Step 7: Test

From the desktop, run ping -c 3 10.99.0.1. From the server, run ping -c 3 10.99.0.2. On either, wg show should report a latest handshake.

## Adding IPv6 inside the tunnel

Generate your own private prefix. This prints one:

```
r=$(openssl rand -hex 5)
echo "fd${r:0:2}:${r:2:4}:${r:6:4}::/64"
```

On each machine, add that machine's IPv6 address to its Address line, separated by a comma and ending in /64. Add the other machine's IPv6 address to the AllowedIPs line, ending in /128. Then run systemctl restart wg-quick@wg0 on both.

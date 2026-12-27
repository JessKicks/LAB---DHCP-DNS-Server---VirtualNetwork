# DHCP and DNS Lab Record

## Status

Exercises 1 to 3 are complete. Exercise 4 (DNS zone) has no results yet. Items marked **(confirm)** were suggested but never verified.

## Environment

| Item | Value |
| --- | --- |
| Hypervisor | VirtualBox on an ARM computer |
| Operating system | Ubuntu Server 26.04 ARM64 |
| Server hostname | `dnsserver` |
| Client hostname | `dnsclient` |
| Server NAT adapter | `enp0s8`, 10.0.2.15 |
| Server lab adapter | `enp0s9`, 192.168.50.1/24 |
| Lab network | Internal Network `labnet`, 192.168.50.0/24 |
| Client MAC address | `08:00:27:9f:fb:2a` |

## 1. Server VM

1. The first VM would not run because it was x86 and the computer is ARM. Rebuilt it with the ARM64 installer.
2. Logged in with the account VirtualBox created. Changed its default password **(confirm)**.
3. Verified sudo access: `sudo whoami` returned `root`.
4. Checked adapters with `ip a`.
5. Created `/etc/netplan/60-lab.yaml`:

```yaml
network:
  version: 2
  ethernets:
    enp0s9:
      addresses: [192.168.50.1/24]
```

```bash
sudo chmod 600 /etc/netplan/60-lab.yaml
sudo netplan apply
```

## 2. Software

1. `kea-dhcp4-server` was at first reported as "unable to locate".
2. After updating the package lists, Kea 3.0.3 installed successfully.
3. Installed DNS and capture tools **(confirm)**:

```bash
sudo apt install bind9 bind9-dnsutils tcpdump
```

4. SSH from the host (port 2222 to 22) was reset on the first try. Suggested fix: install `openssh-server` **(confirm)**.

## 3. Client VM

1. Created a second ARM64 VM.
2. Installed `tcpdump` and `bind9-dnsutils` while on NAT **(confirm)**.
3. Moved its only adapter to Internal Network `labnet`.

## 4. Exercise 1: DHCP server (complete)

1. Backed up the original config to `kea-dhcp4.conf.orig`.
2. Entered the new config. Hit a syntax error.
3. `sudo kea-dhcp4 -t` failed with "Unable to open file" because of directory permissions and AppArmor.
4. Changed the interface, checked as the Kea user and restarted:

```bash
sudo sed -i 's/enp0s8/enp0s9/' /etc/kea/kea-dhcp4.conf
sudo -u _kea kea-dhcp4 -t /etc/kea/kea-dhcp4.conf
sudo systemctl restart kea-dhcp4-server
```

Result: the client received an address from the pool.

## 5. Exercise 2: DHCP traffic (complete)

On the server:

```bash
sudo tcpdump -i enp0s9 -n -v port 67 or port 68
```

On the client **(confirm adapter name)**:

```bash
sudo networkctl reconfigure enp0s8
```

Result: 10 packets captured, showing Offer, Request and ACK for 192.168.50.100, with a 600-second lease, gateway and DNS server 192.168.50.1 and domain `lab.test`.

## 6. Exercise 3: Reservation (complete)

The first edit left no `ip-address` entry, so the whole file `/etc/kea/kea-dhcp4.conf` was rewritten:

```json
{
  "Dhcp4": {
    "interfaces-config": { "interfaces": ["enp0s9"] },
    "valid-lifetime": 600,
    "subnet4": [{
      "id": 1,
      "subnet": "192.168.50.0/24",
      "pools": [{ "pool": "192.168.50.100 - 192.168.50.150" }],
      "reservations": [
        { "hw-address": "08:00:27:9f:fb:2a", "ip-address": "192.168.50.20" }
      ],
      "option-data": [
        { "name": "routers", "data": "192.168.50.1" },
        { "name": "domain-name-servers", "data": "192.168.50.1" },
        { "name": "domain-name", "data": "lab.test" }
      ]
    }]
  }
}
```

Result: the client shows 192.168.50.20, which is inside the subnet and outside the pool.

<img width="1326" height="901" alt="Screenshot 2026-12-26 at 5 56 55 PM" src="https://github.com/user-attachments/assets/d688c838-1fea-44e3-8cc5-0a56a1fdf32c" />


## Next Lab

Create the `lab.test` zone in BIND, then test with:

```bash
dig @192.168.50.1 www.lab.test
```

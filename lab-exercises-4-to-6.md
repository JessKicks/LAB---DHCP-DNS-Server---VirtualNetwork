# DNS Lab: Exercises 4 to 6

## Exercise 4: Build a DNS zone (complete)

On the server, declare the zone (run once, since it appends):

```bash
sudo tee -a /etc/bind/named.conf.local > /dev/null << 'EOF'
zone "lab.test" { type master; file "/etc/bind/db.lab.test"; };
EOF
```

Create the zone file:

```bash
sudo tee /etc/bind/db.lab.test > /dev/null << 'EOF'
$TTL 300
@       IN SOA ns1.lab.test. admin.lab.test. (1 3600 600 86400 300)
@       IN NS  ns1.lab.test.
ns1     IN A   192.168.50.1
client  IN A   192.168.50.20
www     IN CNAME ns1
EOF
```

Check and restart:

```bash
sudo named-checkconf
sudo named-checkzone lab.test /etc/bind/db.lab.test
sudo systemctl restart named
```
<img width="869" height="568" alt="Screenshot 2026-12-26 at 6 52 27 PM" src="https://github.com/user-attachments/assets/b5294ee5-0f2c-4496-a98c-37b192c54199" />

Test on the client:

```bash
dig @192.168.50.1 www.lab.test
ping -c 3 client.lab.test
```
<img width="1392" height="967" alt="Screenshot 2026-12-26 at 6 52 41 PM" src="https://github.com/user-attachments/assets/c771262e-548f-4bda-8355-1e6870c07617" />

## Exercise 5: Reverse lookups (complete)

On the server, declare the reverse zone (run once):

```bash
sudo tee -a /etc/bind/named.conf.local > /dev/null << 'EOF'
zone "50.168.192.in-addr.arpa" { type master; file "/etc/bind/db.192.168.50"; };
EOF
```

Create the zone file:

```bash
sudo tee /etc/bind/db.192.168.50 > /dev/null << 'EOF'
$TTL 300
@    IN SOA ns1.lab.test. admin.lab.test. (1 3600 600 86400 300)
@    IN NS  ns1.lab.test.
1    IN PTR ns1.lab.test.
20   IN PTR client.lab.test.
EOF
```

Check and restart:

```bash
sudo named-checkconf
sudo named-checkzone 50.168.192.in-addr.arpa /etc/bind/db.192.168.50
sudo systemctl restart named
```
<img width="869" height="568" alt="Screenshot 2026-12-26 at 7 01 33 PM" src="https://github.com/user-attachments/assets/7e78b8f6-5cb0-453d-977d-51ab6031f9a9" />

Test on the client:

```bash
dig -x 192.168.50.20
dig -x 192.168.50.1
```
<img width="1392" height="967" alt="Screenshot 2026-12-26 at 7 02 19 PM" src="https://github.com/user-attachments/assets/d5f54ebb-5cb6-46a8-84be-85e79e2bd20d" />

Note: without a trailing dot, BIND appends the zone name to a name in a zone file.

## Exercise 6: Caching and TTL (in progress)

On the client, look up the name so it is cached:

```bash
dig client.lab.test
```

On the server, change the address to .30 and raise the serial to 2:

```bash
sudo sed -i -e 's/(1 /(2 /' -e '/^client/s/192.168.50.20/192.168.50.30/' /etc/bind/db.lab.test
sudo named-checkzone lab.test /etc/bind/db.lab.test
sudo rndc reload
```

On the client, look up the name again:

```bash
dig client.lab.test
```
<img width="1392" height="967" alt="Screenshot 2026-12-26 at 7 17 13 PM" src="https://github.com/user-attachments/assets/f660281c-9627-4c87-8bde-06e65d78523f" />

This may still show .20 while the cached answer's TTL has not expired.

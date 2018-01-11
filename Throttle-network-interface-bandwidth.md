This uses 'tc' command to configure traffic control in linux kernel that is available in most of the linux distros

* Define the rules to limit the interface bandwidth
```
sudo tc qdisc add dev eth0 handle 1: root htb default 11
sudo tc class add dev eth0 parent 1: classid 1:1 htb rate 1kbps
sudo tc class add dev eth0 parent 1:1 classid 1:11 htb rate 1kbps
```

* Clear the rules as below
```
sudo tc qdisc del dev eth0 root
```
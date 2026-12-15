https://tryhackme.com/room/hh-room404-804573bf

1. We run nmap scan for host and find it runs a webserver
`nmap -Pn -sV ip_addr`

2. using dirbuster, we find subdomains of the IP Address
`dirbuster -u IP_ADDR`
we find it has alot of  `git` subdirectories. Hence we use git-dumper

3. We install git-dumper and continue as:

```shell
sudo apt install git-dumper
git-dumper https://ip_addr:8080/.git loot
ls -la loot
cat loot/README.md
```

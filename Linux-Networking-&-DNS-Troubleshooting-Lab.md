# Overview

*This project documents practical Linux networking and DNS troubleshooting commands used in real-world DevOps, SRE, and Cloud environments.*

The lab covers:

* Port scanning

* Socket inspection

* Process-port mapping

* DNS record analysis

* Network path tracing

* Connectivity testing

* HTTP debugging 

## 📡 1️⃣ Nmap – Network Scanning

nmap is used for discovering hosts and open ports.

**Install**

```bash
sudo apt install nmap
```
**Basic Scan**
```bash
nmap <target-ip>
```
**Scans top 1000 TCP ports.**

**Scan Specific Port**
```bash
nmap -p 22 <target-ip>
```
**Scan Port Range**
```bash
nmap -p 1-1000 <target-ip>
```
**Scan All Ports**
```bash
nmap -p- <target-ip>
```
**Service Version Detection**
```bash
sudo nmap -sV <target-ip>
```
**UDP Scan**
```bash
sudo nmap -sU -p 53 <target-ip>
```
**Host Discovery (No Port Scan)**
```bash
nmap -sn 192.168.1.0/24 
```

## 🔍 2️⃣ ss – Modern Socket Inspection Tool

** ss replaces netstat and is faster.**

** Show Listening TCP Ports**
```bash
ss -ltn
```
**Show Listening + Process Info**
```bash
sudo ss -ltnp
```
**Show UDP Listening Ports**
```bash
ss -lun
```
**Show Active TCP Connections**
```bash
ss -ant
```
**Filter by Port**
```bash
ss -ltn | grep 8080
```
**Summary Statistics**
```bash
ss -s
```
## 🧭 3️⃣ netstat – Legacy Tool

**Install if needed:**
```bash
sudo apt install net-tools
```
**Show Listening Ports** 
```bash
netstat -tulnp
```
**Show Routing Table**
```bash
netstat -r
```

**Modern alternative:**
```bash
ip route
```

## 📂 4️⃣ lsof – List Open Files (Including Ports)

**lsof shows which process owns which port or file.**

**Show All Network Connections**
```bash
sudo lsof -i
```
**Check Specific Port**
```bash
sudo lsof -i :8000
```
**Find Deleted Files Still in Use**
```bash
sudo lsof | grep deleted
```
## 🌐 5️⃣ nslookup – Basic DNS Queries

**Install:**
```bash
sudo apt install dnsutils
```

**Basic Lookup** 
```bash
nslookup google.com
```
**Query Specific DNS Server** 

```bash
nslookup google.com 8.8.8.8
```
**Query Record Types**

```bash
nslookup -type=MX google.com
nslookup -type=NS google.com
nslookup -type=TXT google.com
nslookup -type=AAAA google.com
```
**Reverse Lookup**
```bash
nslookup 8.8.8.8
```
## 🔎 6️⃣ dig – Advanced DNS Debugging
**Basic Query**
```bash
dig google.com
```
**Clean Output**
```bash
dig google.com +short
```
**Specific Record Types** 

```bash
dig google.com MX
dig google.com NS
dig google.com TXT
dig google.com AAAA
```
**Query Specific DNS Server**

```bash
dig @8.8.8.8 google.com
``` 
**Reverse Lookup**

```bash
dig -x 8.8.8.8
```
**Trace Full DNS Resolution**
```bash
dig google.com +trace
```
**Show Only Answer Section**

```bash
dig google.com +noall +answer
```

## 🌍 7️⃣ host – Quick DNS Lookup
**Basic Lookup** 
```bash
host google.com
```
**Reverse Lookup** 
```bash
host 8.8.8.8
```
**Query Specific Record** 
```bash
host -t MX google.com
```
## 🛣 8️⃣ traceroute – Network Path Analysis

**Shows the path packets take to reach a destination.**

**Install**  

```bash
sudo apt install traceroute
```

**Basic Usage**
```bash
traceroute google.com
```
**Use ICMP Instead of UDP** 
```bash
traceroute -I google.com
```
**Limit Hops**
```bash
traceroute -m 10 google.com
```
## 🔌 9️⃣ nc (Netcat) – Port & Connectivity Testing
**Test TCP Port** 

```bash
nc -zv google.com 443
```

**Start TCP Listener** 

```bash
nc -l 9000

``` 
**Start UDP Listener**
```bash
nc -u -l 9999
```
**Send UDP Packet** 
```bash
echo "hello" | nc -u localhost 9999

```

## 🌊 🔟 curl – HTTP/HTTPS Testing

**Used for testing APIs and web servers.**

**Basic Request**  

```bash
curl http://example.com
```

**Show Headers Only** 
```bash
curl -I http://example.com
```
**Verbose Mode**
```bash
curl -v http://example.com
```
**Test HTTPS with Debug** 
```bash
curl -vk https://example.com

```
**Send POST Request** 
```bash
curl -X POST http://example.com/api
```
## 🧠 Real-World Debugging Workflow

**When an application is not accessible:**

**1️⃣ Check if service is listening** 
```bash
sudo ss -ltnp
```
**2️⃣ Check which process owns port**
```bash
sudo lsof -i :8080
```
**3️⃣ Check DNS resolution** 
```bash
dig domain.com +short
```
**4️⃣ Check connectivity** 

```bash
nc -zv domain.com 443
```
**5️⃣ Trace network path** 
```bash
traceroute domain.com
```
**6️⃣ Test HTTP response** 
```bash
curl -v http://domain.com
```
## 🎯 Learning Outcome

**After completing this lab, you can:**

* Identify open ports

* Detect exposed services

* Map processes to ports

* Debug DNS issues

* Analyze mail routing (MX records)

* Trace packet routes

* Test API endpoints

* Troubleshoot connectivity issues
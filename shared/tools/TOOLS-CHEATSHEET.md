# CTF Tools Cheatsheet

> Quick reference during competition. Add your own!

---

## Web Exploitation

### Gobuster — Directory Bruteforce
```bash
gobuster dir -u http://target -w /usr/share/wordlists/dirb/common.txt
```

### SQLMap — SQL Injection
```bash
sqlmap -u "http://target/page?id=1" --dbs
sqlmap -u "http://target/page?id=1" -D dbname --tables
sqlmap -u "http://target/page?id=1" -D dbname -T tablename --dump
```

### curl — Manual HTTP Requests
```bash
curl -X POST http://target/login -d "user=admin&pass=test" -v
curl -b "cookie=value" http://target/admin
```

### XSS Payloads
```
<script>alert(1)</script>
<img src=x onerror=alert(1)>
"><script>alert(document.cookie)</script>
```

---

## Forensics

### Strings — Find readable text in binary
```bash
strings file.bin | grep -i flag
strings -n 10 file.bin    # minimum 10 chars
```

### Exiftool — Metadata
```bash
exiftool image.jpg
```

### Binwalk — Embedded files
```bash
binwalk file.bin
binwalk -e file.bin    # extract
```

### Wireshark Filters
```
http.request.method == "POST"
tcp.stream eq 0
frame contains "flag"
ip.addr == 10.0.0.1
```

---

## Cryptography

### Base64
```bash
echo "encoded" | base64 -d
echo "plaintext" | base64
```

### Hash Identification
```bash
hashid "hash_here"
hash-identifier
```

### John the Ripper
```bash
john --wordlist=/usr/share/wordlists/rockyou.txt hash.txt
john --show hash.txt
```

### CyberChef
> https://gchq.github.io/CyberChef/
> Use for: encoding/decoding, XOR, AES, rotation ciphers, hex

---

## Network

### Nmap — Port Scanning
```bash
nmap -sV -sC target          # service detection + default scripts
nmap -p- target               # all ports
nmap -sU target               # UDP scan
```

### Netcat — Connections
```bash
nc target 1234                # connect
nc -lvnp 4444                 # listen
```

---

## Reverse Engineering

### GDB Basics
```bash
gdb ./binary
> disassemble main
> break *0x08048490
> run
> info registers
> x/s $eax
```

### Python + pwntools
```python
from pwn import *
r = remote('target', 1234)
r.sendline(b'payload')
r.interactive()
```

---

## OSINT

### Google Dorking
```
site:target.com filetype:pdf
intitle:"index of" site:target.com
"password" site:target.com
```

---

## Quick Reference

| Task | Command |
|------|---------|
| Decode base64 | `echo "..." \| base64 -d` |
| Find files by name | `find / -name "flag*" 2>/dev/null` |
| Search file contents | `grep -ri "flag" /path/` |
| Check file type | `file mystery_file` |
| Hex dump | `xxd file \| head` |
| Download file | `wget http://target/file` |
| Python HTTP server | `python3 -m http.server 8000` |
| Listen on port | `nc -lvnp 4444` |

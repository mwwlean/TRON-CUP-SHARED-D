# CTF Tools Cheatsheet

Quick reference during competition.

## Web Exploitation

Directory bruteforce with Gobuster.

```bash
gobuster dir -u http://target -w /usr/share/wordlists/dirb/common.txt
```

SQL injection with SQLMap.

```bash
sqlmap -u "http://target/page?id=1" --dbs
sqlmap -u "http://target/page?id=1" -D dbname --tables
sqlmap -u "http://target/page?id=1" -D dbname -T tablename --dump
```

Manual HTTP requests with curl.

```bash
curl -X POST http://target/login -d "user=admin&pass=test" -v
curl -b "cookie=value" http://target/admin
```

Common XSS payloads.

```
<script>alert(1)</script>
<img src=x onerror=alert(1)>
"><script>alert(document.cookie)</script>
```

## Forensics

Find readable text in a binary file.

```bash
strings file.bin | grep -i flag
```

Read metadata from an image.

```bash
exiftool image.jpg
```

Extract embedded files.

```bash
binwalk -e file.bin
```

Useful Wireshark filters.

```
http.request.method == "POST"
frame contains "flag"
ip.addr == 10.0.0.1
```

## Cryptography

Base64 decode and encode.

```bash
echo "encoded" | base64 -d
echo "plaintext" | base64
```

Crack hashes with John the Ripper.

```bash
john --wordlist=/usr/share/wordlists/rockyou.txt hash.txt
john --show hash.txt
```

CyberChef is at https://gchq.github.io/CyberChef/ and handles encoding, decoding, XOR, AES, rotation ciphers, and hex.

## Network

Port scanning with Nmap.

```bash
nmap -sV -sC target
nmap -p- target
```

Connect or listen with Netcat.

```bash
nc target 1234
nc -lvnp 4444
```

## Reverse Engineering

GDB basics.

```bash
gdb ./binary
> disassemble main
> break *0x08048490
> run
> info registers
```

Python with pwntools.

```python
from pwn import *
r = remote('target', 1234)
r.sendline(b'payload')
r.interactive()
```

## Quick Reference

| Task | Command |
|------|---------|
| Decode base64 | `echo "..." \| base64 -d` |
| Find files by name | `find / -name "flag*" 2>/dev/null` |
| Search file contents | `grep -ri "flag" /path/` |
| Check file type | `file mystery_file` |
| Hex dump | `xxd file \| head` |
| Download a file | `wget http://target/file` |
| Python HTTP server | `python3 -m http.server 8000` |
| Listen on a port | `nc -lvnp 4444` |

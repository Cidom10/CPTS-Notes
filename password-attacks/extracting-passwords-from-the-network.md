# Extracting Passwords from the Network

## Cred Hunting in Network Traffic

| Unencrypted Protocol | Encrypted Counterpart      | Description                                                                 |
| -------------------- | -------------------------- | --------------------------------------------------------------------------- |
| `HTTP`               | `HTTPS`                    | Used for transferring web pages and resources over the internet.            |
| `FTP`                | `FTPS/SFTP`                | Used for transferring files between a client and a server.                  |
| `SNMP`               | `SNMPv3 (with encryption)` | Used for monitoring and managing network devices like routers and switches. |
| `POP3`               | `POP3S`                    | Retrieves emails from a mail server to a local client.                      |
| `IMAP`               | `IMAPS`                    | Accesses and manages email messages directly on the mail server.            |
| `SMTP`               | `SMTPS`                    | Sends email messages from client to server or between mail servers.         |
| `LDAP`               | `LDAPS`                    | Queries and modifies directory services like user credentials and roles.    |
| `RDP`                | `RDP (with TLS)`           | Provides remote desktop access to Windows systems.                          |
| `DNS (Traditional)`  | `DNS over HTTPS (DoH)`     | Resolves domain names into IP addresses.                                    |
| `SMB`                | `SMB over TLS (SMB 3.0)`   | Shares files, printers, and other resources over a network.                 |
| `VNC`                | `VNC with TLS/SSL`         | Allows graphical remote control of another computer.                        |

### Wireshark

It features a powerful [filter engine](https://www.wireshark.org/docs/man-pages/wireshark-filter.html) that allows for efficient searching through both live and captured network traffic. Some basic but useful filters include:

<table><thead><tr><th width="263.4000244140625">Wireshark filter</th><th>Description</th></tr></thead><tbody><tr><td><code>ip.addr == 56.48.210.13</code></td><td>Filters packets with a specific IP address</td></tr><tr><td><code>tcp.port == 80</code></td><td>Filters packets by port (HTTP in this case).</td></tr><tr><td><code>http</code></td><td>Filters for HTTP traffic.</td></tr><tr><td><code>dns</code></td><td>Filters DNS traffic, which is useful to monitor domain name resolution.</td></tr><tr><td><code>tcp.flags.syn == 1 &#x26;&#x26; tcp.flags.ack == 0</code></td><td>Filters SYN packets (used in TCP handshakes), useful for detecting scanning or connection attempts.</td></tr><tr><td><code>icmp</code></td><td>Filters ICMP packets (used for Ping), which can be useful for reconnaissance or network issues.</td></tr><tr><td><code>http.request.method == "POST"</code></td><td>Filters for HTTP POST requests. In the case that POST requests are sent over unencrypted HTTP, it may be the case that passwords or other sensitive information is contained within.</td></tr><tr><td><code>tcp.stream eq 53</code></td><td>Filters for a specific TCP stream. Helps track a conversation between two hosts.</td></tr><tr><td><code>eth.addr == 00:11:22:33:44:55</code></td><td>Filters packets from/to a specific MAC address.</td></tr><tr><td><code>ip.src == 192.168.24.3 &#x26;&#x26; ip.dst == 56.48.210.3</code></td><td>Filters traffic between two specific IP addresses. Helps track communication between specific hosts.</td></tr></tbody></table>

In Wireshark, it's possible to locate packets that contain specific bytes or strings. One way to do this is by using a display filter such as `http contains "passw"`

### Pcredz

[Pcredz](https://github.com/lgandx/PCredz) is a tool that can be used to extract credentials from live traffic or network packet captures. Specifically, it supports extracting the following information:

* Credit card numbers
* POP credentials
* SMTP credentials
* IMAP credentials
* SNMP community strings
* FTP credentials
* Credentials from HTTP NTLM/Basic headers, as well as HTTP Forms
* NTLMv1/v2 hashes from various traffic including DCE-RPC, SMBv1/2, LDAP, MSSQL, and HTTP
* Kerberos (AS-REQ Pre-Auth etype 23) hashes

```
./Pcredz -f demo.pcapng -t -v
```

## Cred Hunting in Network Shares

### Common credential patterns

* Look for keywords within files such as `passw`, `user`, `token`, `key`, and `secret`.
* Search for files with extensions commonly associated with stored credentials, such as `.ini`, `.cfg`, `.env`, `.xlsx`, `.ps1`, and `.bat`.
* Watch for files with "interesting" names that include terms like `config`, `user`, `passw`, `cred`, or `initial`.
* If you're trying to locate credentials within the `INLANEFREIGHT.LOCAL` domain, it may be helpful to search for files containing the string `INLANEFREIGHT\`.
* Keywords should be localized based on the target; if you are attacking a German company, it's more likely they will reference a `"Benutzer"` than a `"User"`.
* Pay attention to the shares you are looking at, and be strategic. If you scan ten shares with thousands of files each, it's going to take a significant amount of time. Shares used by `IT employees` might be a more valuable target than those used for company photos.

With all of this in mind, you may want to begin with basic command-line searches (e.g., `Get-ChildItem -Recurse -Include *.ext \\Server\Share | Select-String -Pattern ...`) before scaling up to more advanced tools. Let's take a look at how we can use `MANSPIDER`, `Snaffler`, `SnafflePy`, and `NetExec` to automate and enhance this credential hunting process.

### Hunting from Windows

The first tool we will cover is [Snaffler](https://github.com/SnaffCon/Snaffler). This is a C# program that, when run on a `domain-joined` machine, automatically identifies accessible network shares and searches for interesting files

```
Snaffler.exe -s
```

Many matches may turn out to be `"false positives"`. Two useful parameters that can help refine Snaffler's search process are:

* `-u` retrieves a list of users from Active Directory and searches for references to them in files
* `-i` and `-n` allow you to specify which shares should be included in the search

Another tool that can be used is [PowerHuntShares](https://github.com/NetSPI/PowerHuntShares), a PowerShell script that doesn't necessarily need to be run on a domain-joined machine. One of its most useful features is that it generates an `HTML report` upon completion, providing an easy-to-use UI for reviewing the results

```ps
# In Powershell:
Invoke-HuntSMBShares -Threads 100 -OutputDirectory c:\Users\Public
```

### Hunting from Linux

#### MANSPIDER

If we don’t have access to a domain-joined computer, or simply prefer to search for files remotely, tools like [MANSPIDER](https://github.com/blacklanternsecurity/MANSPIDER) allow us to scan SMB shares from Linux. It's best to run `MANSPIDER` using the official Docker container to avoid dependency issues

```
docker run --rm -v ./manspider:/root/.manspider blacklanternsecurity/manspider 10.129.234.121 -c 'passw' -u 'mendres' -p 'Inlanefreight2025!'

[+] MANSPIDER command executed: /usr/local/bin/manspider 10.129.234.121 -c passw -u mendres -p Inlanefreight2025!
[+] Skipping files larger than 10.00MB
[+] Using 5 threads
[+] Searching by file content: "passw"
[+] Matching files will be downloaded to /root/.manspider/loot
[+] 10.129.234.121: Successful login as "mendres"
...
```

#### NetExec

A basic scan of network shares for files containing the string `"passw"` can be run with --spider like so:

```
nxc smb 10.129.234.121 -u mendres -p 'Inlanefreight2025!' --spider IT --content --pattern "passw"
```

# Password Cracking Techniques

## Intro to Password Cracking

Hash functions are designed to work in `one direction`. This means it should not be possible to figure out what the original password was based on the hash alone.&#x20;

When attackers attempt to do this, it is called `password cracking`. Common techniques are to use `rainbow tables`, to perform `dictionary attacks`, and typically as a last resort, to perform `brute-force attacks`.

### Rainbow Tables

Rainbow tables are large pre-compiled maps of input and output values for a given hash function.

<table data-search="false"><thead><tr><th>Password</th><th>MD5 Hash</th></tr></thead><tbody><tr><td>123456</td><td>e10adc3949ba59abbe56e057f20f883e</td></tr><tr><td>12345</td><td>827ccb0eea8a706c4c34a16891f84e7b</td></tr><tr><td>123456789</td><td>25f9e794323b453885f5181f1b624d0b</td></tr><tr><td>password</td><td>5f4dcc3b5aa765d61d8327deb882cf99</td></tr><tr><td>iloveyou</td><td>f25a2fc72690b780b2a14e140ef6a9e0</td></tr><tr><td>princess</td><td>8afa847f50a716e64932d995c8e7435a</td></tr><tr><td>1234567</td><td>fcea920f7412b5da7be0cf42b8c93759</td></tr><tr><td>rockyou</td><td>f806fc5a2a0d5ba2471600758452799c</td></tr><tr><td>12345678</td><td>25d55ad283aa400af464c76d713c07ad</td></tr><tr><td>abc123</td><td>e99a18c428cb38d5f260853678922e03</td></tr><tr><td>...SNIP...</td><td>...SNIP...</td></tr></tbody></table>

Because rainbow tables are such a powerful attack, `salting` is used. A `salt`, in cryptographic terms, is a random sequence of bytes added to a password before it is hashed

### Brute Force Attack

A `brute-force` attack involves attempting every possible combination of letters, numbers, and symbols until the correct password is discovered

It is hardly ever used because of how much time it takes for stronger passwords, and is typically replaced by much more efficient `mask attacks`.&#x20;

| Brute-force attempt | MD5 Hash                         |
| ------------------- | -------------------------------- |
| ...SNIP...          | ...SNIP...                       |
| Sxejd               | 2cdc813ef26e6d20c854adb107279338 |
| Sxeje               | 7703349a1f943f9da6d1dfcda51f3b63 |
| Sxejf               | db914f10854b97946046eabab2287178 |
| Sxejg               | c0ceb70c0e0f2c3da94e75ae946f29dc |
| Sxejh               | 4dca0d2b706e9344985d48f95e646ce8 |
| Sxeji               | 66b5fa128df895d50b2d70353a7968a7 |
| Sxejj               | dd7097ba514c136caac321e321b1b5ca |
| Sxejk               | c0eb1193e62a7a57dec2fafd4177f7d9 |
| Sxejl               | 5ad8e1282437da255b866d22339d1b53 |
| Sxejm               | c4b95c1fe6d2a4f22620efd54c066664 |
| ...SNIP...          | ...SNIP...                       |

On a typical company laptop, a tool like `hashcat` might be able to guess over `five million` passwords per second when attacking MD5, while at the same time only managing `ten thousand` per second when targeting a DCC2 hash.

### Dictionary Attacks

Rather than attempting every possible combination of characters, a list containing statistically likely passwords is used. Well-known wordlists for password cracking are [rockyou.txt](https://github.com/brannondorsey/naive-hashcat/releases/download/data/rockyou.txt) and those included in [SecLists](https://github.com/danielmiessler/SecLists).

Note: `rockyou.txt` is a list of over `14 million` real passwords that were leaked when the `RockYou` website was hacked in 2009. Surprisingly, the company made the decision to store all user passwords unencrypted!

## Intro to John the Ripper

[John the Ripper](https://github.com/openwall/john) (aka. `JtR` aka. `john`) is a well-known penetration testing tool used for cracking passwords through various attacks including brute-force and dictionary

### Single Crack mode

`Single crack mode` is a rule-based cracking technique that is most useful when targeting Linux credentials. It generates password candidates based on the victim's username, home directory name, and [GECOS](https://en.wikipedia.org/wiki/Gecos_field) values (full name, room number, phone number, etc.)

Imagine we found the passwd file with the following:

```
r0lf:$6$ues25dIanlctrWxg$nZHVz2z4kCy1760Ee28M1xtHdGoy0C2cYzZ8l2sVa1kIa8K9gAcdBP.GI6ng/qA4oaMrgElZ1Cb9OeXO4Fvy3/:0:0:Rolf Sebastian:/home/r0lf:/bin/bash
```

We can infer the username r0lf, name Rolf Sebastian, and home dir /home/r0lf. Single Crack Mode uses this info to generate passwords and test against the hash

```
> john --single passwd

Using default input encoding: UTF-8
Loaded 1 password hash (sha512crypt, crypt(3) $6$ [SHA512 256/256 AVX2 4x])
Cost 1 (iteration count) is 5000 for all loaded hashes
Will run 4 OpenMP threads
Press 'q' or Ctrl-C to abort, almost any other key for status
[...SNIP...]        (r0lf)     
1g 0:00:00:00 DONE 1/3 (2025-04-10 07:47) 12.50g/s 5400p/s 5400c/s 5400C/s NAITSABESFL0R..rSebastiannaitsabeSr
Use the "--show" option to display all of the cracked passwords reliably
Session completed.
```

### Wordlist Mode

Wordlist mode is used to crack passwords with a dictionary attack

```
john --wordlist=<wordlist_file> <hash_file>
```

Rules, either custom or built-in, can be specified by using the `--rules` argument. These can be applied to generate candidate passwords using transformations such as appending numbers, capitalizing letters and adding special characters.

### Incremental Mode

`Incremental mode` is a powerful, brute-force-style password cracking mode that generates candidate passwords based on a statistical model ([Markov chains](https://en.wikipedia.org/wiki/Markov_chain)).

It is designed to test all character combinations defined by a specific character set, prioritizing more likely passwords based on training data. This mode is the most exhaustive, but also the most time-consuming.

```
john --incremental <hash_file>
```

By default, JtR uses predefined incremental modes specified in its configuration file (`john.conf`), which define character sets and password lengths. You can customize these or define your own to target passwords that use special characters or specific patterns.

```
> grep '# Incremental modes' -A 100 /etc/john/john.conf
```

### Identifying Hash Formats

Sometimes, password hashes may appear in an unknown format, and even John the Ripper (JtR) may not be able to identify them with complete certainty.

One way to get an idea is to consult [JtR's sample hash documentation](https://openwall.info/wiki/john/sample-hashes), or [this list by PentestMonkey](https://pentestmonkey.net/cheat-sheet/john-the-ripper-hash-formats). Another option is to use a tool like [hashID](https://github.com/psypanda/hashID), which checks supplied hashes against a built-in list to suggest potential formats. By adding the `-j` flag, hashID will, in addition to the hash format, list the corresponding JtR format:

```
hashid -j 193069ceb0461e1d40d216e32c79c704

Analyzing '193069ceb0461e1d40d216e32c79c704'
[+] MD2 [JtR Format: md2]
[+] MD5 [JtR Format: raw-md5]
[+] MD4 [JtR Format: raw-md4]
[+] Double MD5 
[+] LM [JtR Format: lm]
[+] RIPEMD-128 [JtR Format: ripemd-128]
[+] Haval-128 [JtR Format: haval-128-4]
[+] Tiger-128 
[+] Skein-256(128) 
[+] Skein-512(128) 
[+] Lotus Notes/Domino 5 [JtR Format: lotus5]
[+] Skype 
[+] Snefru-128 [JtR Format: snefru-128]
[+] NTLM [JtR Format: nt]
[+] Domain Cached Credentials [JtR Format: mscach]
[+] Domain Cached Credentials 2 [JtR Format: mscach2]
[+] DNSSEC(NSEC3) 
[+] RAdmin v2.x [JtR Format: radmin]
```

It is also possible to crack password-protected or encrypted files with JtR. Multiple `"2john"` tools come with JtR that can be used to process files and produce hashes compatible with JtR.

```
> location *2john*
```

## Intro to Hashcat

[Hashcat](https://hashcat.net/) is a well-known password cracking tool for Linux, Windows, and macOS.

Similar to JtR, hashcat supports multiple attack (cracking) modes which can be used to efficiently attack password hashes.

```
hashcat -a 0 -m 0 <hashes> [wordlist, rule, mask, ...]
```

* `-a` is used to specify the `attack mode`
* `-m` is used to specify the `hash type`
* `<hashes>` is a either a hash string, or a file containing one or more password hashes of the same type
* `[wordlist, rule, mask, ...]` is a placeholder for additional arguments that depend on the attack mode

### Attack Modes

Hashcat has many different attack mode, including `dictionary`, `mask`, `combinator`, and `association`

[Dictionary attack](https://hashcat.net/wiki/doku.php?id=dictionary_attack) (`-a 0`) is, as the name suggests, a dictionary attack. The user provides password hashes and a wordlist as input, and Hashcat tests each word in the list as a potential password until the correct one is found or the list is exhausted.

```shell-session
hashcat -a 0 -m 0 e3e3ec5831ad5e7288241960e5d4fdb8 rockyou.txt
```

As was the case with JtR, `rules` can be used to perform specific modifications to passwords to generate even more guesses. The rule files that come with hashcat are typically found under `/usr/share/hashcat/rules`

Imagine an additional md5 hash was leaked from the SQL database: `1b0556a75770563578569ae21392630c`. We weren't able to crack it using `rockyou.txt` alone, so in a subsequent attempt, we might apply some common rule-based transformations. One ruleset we could try is `best64.rule`, which contains 64 standard password modifications—such as appending numbers or substituting characters with their "leet" equivalents

[Mask attack](https://hashcat.net/wiki/doku.php?id=mask_attack) (`-a 3`) is a type of brute-force attack in which the keyspace is explicitly defined by the user. For example, if we know that a password is eight characters long, rather than attempting every possible combination, we might define a mask that tests combinations of six letters followed by two numbers.

| Symbol | Charset                                   |
| ------ | ----------------------------------------- |
| ?l     | abcdefghijklmnopqrstuvwxyz                |
| ?u     | ABCDEFGHIJKLMNOPQRSTUVWXYZ                |
| ?d     | 0123456789                                |
| ?h     | 0123456789abcdef                          |
| ?H     | 0123456789ABCDEF                          |
| ?s     | «space»!"#$%&'()\*+,-./:;<=>?@\[\\]^\_\`{ |
| ?a     | ?l?u?d?s                                  |
| ?b     | 0x00 - 0xff                               |

## Writing Custom Wordlists and Rules

We can use Hashcat to combine lists of names and labels with specific rules to create custom wordlists. Hashcat uses a specific syntax to define characters, words, and their transformations. The complete syntax is documented in the official [Hashcat rule-based attack documentation](https://hashcat.net/wiki/doku.php?id=rule_based_attack)

<table data-header-hidden data-search="false"><thead><tr><th></th><th></th></tr></thead><tbody><tr><td><strong>Function</strong></td><td><strong>Description</strong></td></tr><tr><td><code>:</code></td><td>Do nothing</td></tr><tr><td><code>l</code></td><td>Lowercase all letters</td></tr><tr><td><code>u</code></td><td>Uppercase all letters</td></tr><tr><td><code>c</code></td><td>Capitalize the first letter and lowercase others</td></tr><tr><td><code>sXY</code></td><td>Replace all instances of X with Y</td></tr><tr><td><code>$!</code></td><td>Add the exclamation character at the end</td></tr></tbody></table>

We can use a tool called [CeWL](https://github.com/digininja/CeWL) to scan potential words from a company's website and save them in a separate list. We can then combine this list with the desired rules to create a customized password list—one that has a higher probability of containing the correct password for an employee. We specify some parameters, like the depth to spider (`-d`), the minimum length of the word (`-m`), the storage of the found words in lowercase (`--lowercase`), as well as the file where we want to store the results (`-w`)

```
cewl https://www.inlanefreight.com -d 4 -m 6 --lowercase -w inlane.wordlist
$ wc -l inlane.wordlist

326
```

## Cracking Protected Files

As more companies enhance their IT security infrastructure through training programs and security awareness seminars, it is becoming increasingly common for employees to encrypt sensitive files. Nevertheless, encrypted files can still be cracked and accessed with the right combination of wordlists and tools. In many cases, `symmetric encryption` algorithms such as `AES-256` are used to securely store individual files or folders. In this method, the same key is used for both encryption and decryption.&#x20;

For transmitting files, `asymmetric encryption` is typically employed, which uses two distinct keys: the sender encrypts the file with the recipient's `public key`, and the recipient decrypts it using the corresponding `private ke`y.

Many different extensions correspond to encrypted files—a useful reference list can be found on [FileInfo](https://fileinfo.com/filetypes/encoded). As an example, consider this command we might use to locate commonly encrypted files on a Linux system:

```
for ext in $(echo ".xls .xls* .xltx .od* .doc .doc* .pdf .pot .pot* .pp*");do echo -e "\nFile extension: " $ext; find / -name *$ext 2>/dev/null | grep -v "lib\|fonts\|share\|core" ;done
```

Certain files have a specific header or footer we can use to identify it. For example, SSH keys begin with "`-----BEGIN [...SNIP...] PRIVATE KEY-----`"

To find SSH keys:

```
grep -rnE '^\-{5}BEGIN [A-Z0-9]+ PRIVATE KEY\-{5}$' /* 2>/dev/null
```

To crack encrypted SSH keys, we can use more john tools:

```
locate *2john*
ssh2john.py SSH.private > ssh.hash
john ssh.hash --show
```

### Cracking Protected Documents

Today, most reports, documentation, and information sheets are commonly distributed as Microsoft Office documents or PDFs. John the Ripper (JtR) includes a Python script called `office2john.py`, which can be used to extract password hashes from all common Office document formats.

```
office2john.py Protected.docx > protected-docx.hash
pdf2john.py PDF.pdf > pdf.hash
```

## Cracking Protected Archives

Besides standalone files, we will often run across `archives` and `compressed files`—such as ZIP files—which are protected with a password.

There are many types of archive files. Some of the more commonly encountered file extensions include `tar`, `gz`, `rar`, `zip`, `vmdb/vmx`, `cpt`, `truecrypt`, `bitlocker`, `kdbx`, `deb`, `7z`, and `gzip`.

A comprehensive list of archive file types can be found on [FileInfo](https://fileinfo.com/filetypes/compressed). Rather than typing them out manually, we can also query the data using a one-liner, apply filters as needed, and save the results to a file.

```
curl -s https://fileinfo.com/filetypes/compressed | html2text | awk '{print tolower($1)}' | grep "\." | tee -a compressed_ext.txt
```

The process of cracking an encrypted ZIP file is similar to what we have seen already, except for using a different script to extract the hashes.

```
zip2john zip.zip > zip.hash
john --wordlist=rockyou.txt zip.hash
```

### Cracking OpenSSL encrypted GZIP files

```
file GZIP.gzip 
```

When cracking OpenSSL encrypted files, we may encounter various challenges, including numerous false positives or complete failure to identify the correct password. To mitigate this, a more reliable approach is to use the `openssl` tool within a `for` loop that attempts to extract the contents directly, succeeding only if the correct password is found

```
for i in $(cat rockyou.txt);do openssl enc -aes-256-cbc -d -in GZIP.gzip -k $i 2>/dev/null| tar xz;done
```

### Cracking Bitlocker-encrypted Drives

[BitLocker](https://docs.microsoft.com/en-us/windows/security/information-protection/bitlocker/bitlocker-device-encryption-overview-windows-10) is a full-disk encryption feature developed by Microsoft for the Windows operating system. Available since Windows Vista, it uses the `AES` encryption algorithm with either 128-bit or 256-bit key lengths.

To crack a BitLocker encrypted drive, we can use a script called `bitlocker2john` to [four different hashes](https://openwall.info/wiki/john/OpenCL-BitLocker): the first two correspond to the BitLocker password, while the latter two represent the recovery key

```
bitlocker2john -i Backup.vhd > backup.hashes
grep "bitlocker\$0" backup.hashes > backup.hash
cat backup.hash
> $bitlocker1234...
hashcat -a 0 -m 22100 '$bitlocker1234..." rockyou.txt
```

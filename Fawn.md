# Fawn

<img width="1597" height="198" alt="Fawn" src="https://github.com/user-attachments/assets/0322f608-f9e1-4286-acf2-cf0913ccb82c" />

> **Difficulty:** Very Easy | **Attack Service:** FTP (TCP 21)
>
> **Goal:** Find the running service, log in as `anonymous`, and get the flag.

---

## Before You Start

Complete the basic setup from the main README first:

1. Activate the HTB machine and copy its IP address.
2. Connect to the HTB VPN using OpenVPN.
3. Check connectivity with `ping`.

Once the target responds, follow the steps below.

---

## 1. Scan the target

**Why:** To find open ports and the services running on them.

```bash
sudo nmap -Pn -sC -sV -p- --min-rate 1000 <TARGET_IP>
```

**Result:** Port `21/tcp` is open and running **FTP (File Transfer Protocol)**.

**Screenshot 1: Nmap results**

<img width="775" height="451" alt="n-map" src="https://github.com/user-attachments/assets/5bb1d520-ba15-4d73-af19-745952934ea2" />

---

## 2. Identify the vulnerability

**Why:** FTP is an old file transfer service that sends data without encryption. It is often misconfigured to allow **anonymous login**, meaning anyone can log in without a password. That is the first thing to test.

---

## 3. Connect to the machine

```bash
ftp <TARGET_IP>
```

At the login prompt, use the username:

```text
anonymous
```

Leave the password empty and press Enter. It logged us in **without a password**.


---

## 4. Explore the files

```bash
ls
```

We can see the file we need: `flag.txt`.

**Screenshot 2: ftc**
<img width="939" height="399" alt="ftp" src="https://github.com/user-attachments/assets/b7cfd768-392d-449f-a052-7b20f1942088" />


---

## 5. Download the flag

```bash
get flag.txt
```

This downloads `flag.txt` to our own machine. Type `exit` to leave FTP.


---

## 6. Read the flag

On our machine, go to the folder where the file was saved and read it:

```bash
cat flag.txt
```

Copy the flag and submit it on Hack The Box.

**Screenshot 3: Flag**

<img width="409" height="68" alt="flag" src="https://github.com/user-attachments/assets/d57f2eca-c9f6-456c-b389-a27db9ae721d" />


---

## Security Findings

- **Exposed service:** FTP on TCP 21.
- **Weakness:** Anonymous login allowed with no password.
- **Impact:** Anyone on the network can read and download files from the server.
- **Fix:** Disable anonymous FTP access. Use SFTP or SSH instead, since FTP is not encrypted.

---

**Status:** `[Completed]`

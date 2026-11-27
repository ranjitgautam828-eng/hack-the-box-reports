# Meow

> **Difficulty:** Very Easy | **Attack Service:** Telnet (TCP 23)
>
> **Goal:** Find the running service, log in with default credentials, and get the flag.

---

## Attack Methodology Summary

1. Activate the HTB machine.
2. Connect to the HTB VPN using OpenVPN.
3. Check connectivity with `ping`.
4. Scan the target.
5. Identify the vulnerability.
6. Connect to the machine.
7. Escalate to root if required.
8. Read `flag.txt` and submit the flag.

---

## 1. Activate the HTB machine

**Why:** We need a running target and its IP address.

Start the machine on HTB and copy its IP address. Also download your VPN file (`.ovpn`) from HTB.

**Screenshot 1: HTB machine activated**

<img width="1572" height="647" alt="machine_start" src="https://github.com/user-attachments/assets/abbaa8c0-4203-4099-a0f7-350d0ea7a3de" />

---

## 2. Connect to the VPN

**Why:** The VPN puts our machine on the same network as the target.

```bash
sudo openvpn your-htb-file.ovpn
```

Keep this terminal running and open a new terminal for the next steps.

**Screenshot 2: VPN connected**

<img width="661" height="333" alt="vpn_running" src="https://github.com/user-attachments/assets/710484ff-4bdb-410e-b00a-0e26e062e7f2" />

---

## 3. Check connectivity

**Why:** To confirm we can reach the target.

```bash
ping <TARGET_IP>
```

Replies mean the target is reachable. No reply does not always mean it is down, since ICMP can be blocked. Stop with `CTRL + C`.

**Screenshot 3: Ping test**

<img width="586" height="328" alt="ping" src="https://github.com/user-attachments/assets/ca193bd2-f7b1-4239-934c-e4ad8f116d9b" />

---

## 4. Scan the target

**Why:** To find open ports and the services running on them.

```bash
sudo nmap -Pn -sC -sV -p- --min-rate 1000 <TARGET_IP>
```

| Option | Purpose |
|---|---|
| `-Pn` | Skip host discovery, treat target as online |
| `-sC` | Run default scripts |
| `-sV` | Detect service versions |
| `-p-` | Scan all 65535 ports |
| `--min-rate 1000` | Send at least 1000 packets per second |

**Result:** Port `23/tcp` is open and running **Telnet**.

**Screenshot 4: Nmap results**

<img width="785" height="223" alt="nmap_scan" src="https://github.com/user-attachments/assets/d7d25453-7d35-403a-8726-508b4006fc45" />

---

## 5. Identify the vulnerability

**Why:** Telnet is an old, unencrypted remote login service. It is often left with weak or default credentials, so that is the first thing to test.

---

## 6. Connect to the machine

```bash
telnet <TARGET_IP>
```

At the login prompt, try the default username:

```text
root
```

It logged us in **without asking for a password**.

**Screenshot 5: Telnet login**

<img width="488" height="253" alt="login in the telnet" src="https://github.com/user-attachments/assets/034106ec-c89e-4811-a4c4-60d61fd1c954" />

---

## 7. Escalate to root

Not needed. We logged in as `root` directly.

---

## 8. Get the flag

```bash
ls
cat flag.txt
```

Copy the flag and submit it on Hack The Box.

**Screenshot 6: Flag**

<img width="653" height="588" alt="capture _flag" src="https://github.com/user-attachments/assets/f8310d7b-1e6f-4896-8461-8fc912804487" />

---

## Security Findings

- **Exposed service:** Telnet on TCP 23.
- **Weakness:** Default `root` login with no password.
- **Impact:** Anyone on the network gets full root access.
- **Fix:** Replace Telnet with SSH, and disable default or empty passwords.

---

**Status:** `[Completed]`

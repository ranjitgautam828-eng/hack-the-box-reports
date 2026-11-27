# Dancing
<img width="1604" height="236" alt="intro" src="https://github.com/user-attachments/assets/a75c5682-0846-44f6-95c0-104c859f4cb5" />


> **Difficulty:** Very Easy | **OS:** Windows | **Attack Service:** SMB (TCP 445)
>
> **Goal:** Find the SMB shares, access one without a password, and get the flag.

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
nmap -Pn -sC -sV -p- --min-rate 1000 <TARGET_IP>
```

**Result:** Several Windows ports are open. The most interesting one is `445/tcp` (**SMB**), which Windows uses for file and folder sharing.

| Port | Service | What it does |
|---|---|---|
| 135 | MSRPC | Windows Remote Procedure Call |
| 139 | NetBIOS | Legacy Windows networking |
| 445 | SMB | File and printer sharing |
| 5985 | WinRM | Windows remote management |

**Screenshot 1: Nmap results**

<img width="792" height="576" alt="n-map" src="https://github.com/user-attachments/assets/1832589a-c79e-46f6-a7ea-4f53d97b5c45" />


---

## 2. Identify the vulnerability

**Why:** SMB shares files across a network. If the permissions are set wrong, anyone can access them without a password. An open SMB port is not a vulnerability by itself, so we need to test it.

---

## 3. List the SMB shares

```bash
smbclient -L //<TARGET_IP>/ -N
```

- `-L` lists the available shares.
- `-N` means no password, so we are testing anonymous access.

**Result:** Four shares were found.

| Share | Description |
|---|---|
| `ADMIN$` | Default administrative share |
| `C$` | Default share for the C: drive |
| `IPC$` | Used for inter-process communication |
| `WorkShares` | Not a default share, so worth checking |

`WorkShares` stands out because the other three are standard Windows shares.

**Screenshot 2: Share names**

<img width="778" height="214" alt="sharename" src="https://github.com/user-attachments/assets/384ca9f2-52b0-46e6-a0f3-187375bc5ee5" />


---

## 4. Connect to the machine

```bash
smbclient //<TARGET_IP>/WorkShares -N
```

We got the `smb: \>` prompt **without a password**. The server allows anonymous access to this share.


---

## 5. Explore the share
we found two directories and explore both found worknotes.txt on Amy.J, which contain simple instruction and James.P contain the flad.txt, we needed,

```bash
ls
```

Two directories are inside: `Amy.J` and `James.P`.

- `Amy.J` contains `worknotes.txt`.
- `James.P` contains `flag.txt`.

Useful SMB commands:

| Command | Purpose |
|---|---|
| `ls` | List files |
| `cd` | Change directory |
| `get` | Download a file |
| `exit` | Close the session |

**Screenshot 3: SMB command and anonymous login**

<img width="936" height="658" alt="smb" src="https://github.com/user-attachments/assets/d79e03d8-d7d5-482d-b744-1ffdce10155c" />

---

## 6. Download and read the flag

```bash
cd James.P
get flag.txt
exit
```

Back on our own machine, read the file:

```bash
cat flag.txt
```

Copy the flag and submit it on Hack The Box.

**Screenshot 4: Flag**

<img width="310" height="68" alt="flag" src="https://github.com/user-attachments/assets/3ce147d1-2f30-4eb0-8a6e-8cce8f206b8f" />


---

## 7. Escalate to root

Not needed. The flag was reachable through anonymous access.

---

## Extra: RPC enumeration

We also tried RPC to see if anonymous access would reveal more system information.

```bash
rpcclient -U "" -N <TARGET_IP>
```

The session opened, but both tests were denied:

| Command | Result |
|---|---|
| `srvinfo` | `NT_STATUS_ACCESS_DENIED` |
| `lsaquery` | `NT_STATUS_ACCESS_DENIED` |

**Lesson:** Connecting to a service and being allowed to use it are different things. Failed tests are still useful findings.

---

## Security Findings

- **Exposed service:** SMB on TCP 445.
- **Weakness:** The `WorkShares` share allows anonymous access.
- **Impact:** Anyone on the network can read and download files from the share.
- **Fix:** Disable anonymous access to shares and restrict permissions to the users who need them.

> This machine needed no software exploit. The problem was a **misconfiguration**, not a bug.

---

**Status:** `[Completed]`

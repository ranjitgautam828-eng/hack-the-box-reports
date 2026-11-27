# Meow
>**Description:** `A basic machine with Telnet (TCP port 23) exposed. The
objective is to identify the running service, gain access using default
credentials, and retrieve the flag.`\
> **Machine Difficulty:** `Very Easy`\
> **Attack Service:** `Telnet`
------------------------------------------------------------------------

## 1. Activate the HTB machine

1.  Start the target machine on Hack The Box.
2.  Copy its assigned IP address.
3.  Download VPN file from HTB and use it for vpn connection from your machine.

**Screenshot 1: HTB machine activated**

<img width="1572" height="647" alt="machine_start" src="https://github.com/user-attachments/assets/abbaa8c0-4203-4099-a0f7-350d0ea7a3de" />


## 2. Establish the VPN connection

Run the following command in a Kali Linux terminal:

``` bash
sudo openvpn your-htb-file.ovpn
```
your-htb-file.ovpn = name of vpn file you download from HTB.
Keep this terminal running while working on the machine. Open another
terminal for the remaining commands.

**Screenshot 2: OpenVPN connection established**
<img width="661" height="333" alt="vpn_running" src="https://github.com/user-attachments/assets/710484ff-4bdb-410e-b00a-0e26e062e7f2" />


## 3. Check connectivity

Ping the target machine:

``` bash
ping <TARGET_IP>
```

-   Replies indicate that the target is responding to ICMP.
-   No response does not always mean the machine is unreachable; ICMP
    may be blocked.

Stop the ping with `CTRL + C`.

**Screenshot 3 --- Connectivity test**

<img width="586" height="328" alt="ping" src="https://github.com/user-attachments/assets/ca193bd2-f7b1-4239-934c-e4ad8f116d9b" />

## 4. Perform reconnaissance with Nmap (Searching exposed port)

Run a basic TCP scan:

``` bash
sudo nmap -Pn -sC -sV -p- --min-rate 1000 <TARGET_IP>
```

### Command breakdown

  -----------------------------------------------------------------------
  Option                              Purpose
  ----------------------------------- -----------------------------------
  `-Pn`                               Skip host discovery and treat the
                                      target as online

  `-sC`                               Run Nmap's default scripts

  `-sV`                               Detect service and version
                                      information

  `-p-`                               Scan all TCP ports (1--65535)

  `--min-rate 1000`                   Ask Nmap to send packets at a
                                      minimum target rate of 1,000 per
                                      second
  -----------------------------------------------------------------------

### Scan result

The scan identified Telnet running on TCP port 23.

  Port     State   Service
  -------- ------- ---------
  23/TCP   Open    Telnet

**Screenshot 4: Nmap scan results**

<img width="785" height="223" alt="nmap_scan" src="https://github.com/user-attachments/assets/d7d25453-7d35-403a-8726-508b4006fc45" />

## 5. Connect to Telnet 

Since TCP port 23 is open, connect to the target:

``` bash
telnet <TARGET_IP>
```

At the login prompt, try the default username used for this machine:

``` text
root
```

The machine allowed access using this default login without requiring a
password.

**Screenshot 5: Telnet login and access**

<img width="488" height="253" alt="login in the telnet" src="https://github.com/user-attachments/assets/034106ec-c89e-4811-a4c4-60d61fd1c954" />

## 6. Explore the machine and retrieve the flag 

After logging in, list the files:

``` bash
ls
```

The required flag file is:

``` text
flag.txt
```

Read the file:

``` bash
cat flag.txt
```

Copy the flag and submit it on Hack The Box.

**Screenshot 6: Flag file and contents**

<img width="653" height="588" alt="capture _flag" src="https://github.com/user-attachments/assets/f8310d7b-1e6f-4896-8461-8fc912804487" />

## 7. Attack methodology summary

1.  Activate the HTB machine.
2.  Connect to the HTB VPN using OpenVPN.
3.  Check connectivity with `ping`.
4.  Scan the target with Nmap.
5.  Identify Telnet on TCP port 23.
6.  Connect using the Telnet client.
7.  Try the default `root` login.
8.  Read `flag.txt` and submit the flag.

## 8. Security findings

-   **Exposed service:** Telnet on TCP port 23.
-   **Authentication weakness:** Default root login was accepted.
-   **Impact:** An unauthenticated or weakly authenticated remote user
    could obtain root access on this machine.
-   **Security lesson:** Telnet does not encrypt traffic. It should
    generally be replaced with SSH, and default credentials should be
    changed or disabled.

## 9. Notes and observations

Basic machine to start.

------------------------------------------------------------------------

**Completion status:** `[Not started / In progress / Completed]`

**HTB flag submitted:** `[Yes / No]`

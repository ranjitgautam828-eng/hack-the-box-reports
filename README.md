<p align="center">
  <img width="100%" alt="Hack The Box Reports banner" src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,100:9FEF00&height=230&section=header&text=HACK%20THE%20BOX&fontSize=62&fontColor=ffffff&fontAlignY=38&animation=fadeIn&desc=Machines%20Completed%3A%202&descSize=26&descAlignY=62&descColor=ffffff">
</p>

<p align="center">
  <img alt="Typing animation" src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1200&color=9FEF00&center=true&vCenter=true&width=750&lines=Machines+Completed%3A+2;Retired+%26+Starting+Point+machines+only;Walkthroughs+%2B+how+I+think+about+them">
</p>

# Hack The Box Reports

Walkthroughs and notes from my Hack The Box practice, written as a mix of learning log and research.

Each report explains **what I did, how I thought about it, and why it worked**. The goal is to understand how real services and systems behave, and how they can be tested.

---

## About This Repo

Knowing how a computer works is one thing. Knowing how real systems and services run in the real world is another. Hack The Box is a good place to learn that, because every machine runs a different service (Telnet, FTP, web servers, databases and more), each with its own weaknesses.

For every machine I try to answer:

- What service is running, and what is it used for in real life?
- How did I find the weakness?
- Why did the attack work?
- How should the service have been secured?

---

## What Is Included

Only machines where publishing a walkthrough is allowed:

- **Retired machines**
- **Starting Point machines**

I do **not** publish walkthroughs for active machines. Those are done privately, and I will add them once it is allowed.

---

## Getting Started (Same for Every Machine)

Before attacking any machine, you need to set up your connection. I do not repeat these steps in every report.

### 1. Activate the HTB machine

Start the machine on Hack The Box and copy its IP address. Also download your VPN file (`.ovpn`) from HTB.

### 2. Connect to the HTB VPN

```bash
sudo openvpn your-htb-file.ovpn
```

Keep this terminal running and open a new one for the rest of the work.

**Why use a VPN?** The target machine lives on HTB's private network. The VPN connects your computer to that network, so both machines are on the same "lane" and can talk to each other.

### 3. Check connectivity (do not skip this)

```bash
ping <TARGET_IP>
```

Replies mean you can reach the target. No reply does not always mean it is down, since ICMP can be blocked. Stop with `CTRL + C`.

> **Tip from experience:** Sometimes you are not actually connected. If there are no replies, download a fresh VPN file and reconnect, then check connectivity again. I have run `nmap` many times without being connected and wasted a lot of time.

> **Full example with screenshots:** see [Meow.md](Meow.md). It is the only report that covers these three setup steps in detail.

---

## Attack Methodology

This is the general approach I follow on every machine:

1. Activate the HTB machine.
2. Connect to the HTB VPN using OpenVPN.
3. Check connectivity with `ping`.
4. Scan the target.
5. Identify the vulnerability.
6. Connect to the machine.
7. Escalate to root if required.
8. Read the flag(s) and submit.

Steps 1 to 3 are the setup above. Reports for other machines start from step 4: reconnaissance to find which services are running, then finding a weakness and getting in.

### User flag and root flag

Easy machines often give you the flag right away. Harder machines usually have **two flags**:

- **User flag:** found after getting a normal user account on the machine.
- **Root flag:** found after escalating privileges to root (administrator), which gives full control.

That is why step 7 exists. Some machines need it, and some do not.

---

## Disclaimer

This repo is for learning and research only. All testing is done on Hack The Box machines that I am allowed to attack. Do not use these techniques against systems you do not own or have permission to test.

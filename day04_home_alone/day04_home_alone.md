# TryHackMe Advent of Cyber 2026 — Day 4: Home Alone

## Overview

McSkidy finds an old machine in the Wareville Data Centre and checks what is running on it. This room covers basic Linux navigation, reading files, checking system health, and investigating a local service.

## Finding the machine and its history

I identified the current directory, its contents, the logged-in user, and the host:

```text
mcskidy@ECTO1-WEB:~$ pwd
/home/mcskidy
mcskidy@ECTO1-WEB:~$ ls
notes.txt
mcskidy@ECTO1-WEB:~$ whoami
mcskidy
mcskidy@ECTO1-WEB:~$ hostname
ECTO1-WEB
```

The machine had been running for over a year:

```text
mcskidy@ECTO1-WEB:~$ uptime -p
up 396 days, 21 hours, 0 minutes
```

The only visible file in the home directory was a note about an old project:

```text
mcskidy@ECTO1-WEB:~$ cat notes.txt
2025-11-02 23:07
starting development
TODO: think of a name

2025-11-09 21:47
things are not great, branching is horrible
might need to use regex
thought of calling it ELIZA but could be misleading
TECHNO does not sound right either
TODO: find a proper name

2025-11-15 01:17
it does something, not sure what
answers are all over the place
named it ECTO1 in the end, it sounds nice
TODO: polish the interface

2025-11-16 16:40
milk
potatoes
eggs
candy
TODO: use a real grocery list app

2025-11-30 11:56
leaving everything running before the holidays
hope nothing breaks
TODO: add guardrails
```

The note identifies the project as **ECTO1** and says it was left running over the holidays.

## Checking system health

```text
mcskidy@ECTO1-WEB:~$ lsb_release -a
No LSB modules are available.
Distributor ID: Ubuntu
Description:    Ubuntu 24.04.4 LTS
Release:        24.04
Codename:       noble
mcskidy@ECTO1-WEB:~$ free -h
               total        used        free      shared  buff/cache   available
Mem:           435Mi       289Mi        29Mi       1.2Mi       152Mi       146Mi
Swap:             0B          0B          0B
mcskidy@ECTO1-WEB:~$ df -h
Filesystem      Size  Used Avail Use% Mounted on
/dev/root        20G   17G  2.5G  88% /
tmpfs           218M     0  218M   0% /dev/shm
tmpfs            88M  844K   87M   1% /run
tmpfs           5.0M     0  5.0M   0% /run/lock
tmpfs            44M   12K   44M   1% /run/user/1001
mcskidy@ECTO1-WEB:~$ systemctl status
● ECTO1-WEB
    State: running
    Units: 420 loaded (incl. loaded aliases)
     Jobs: 0 queued
   Failed: 0 units
    Since: Sun 2025-11-02 20:07:44 UTC; 396 days ago
  systemd: 255.4-1ubuntu8.16
```

The host was running Ubuntu 24.04.4 LTS. Its root filesystem was 88% full, and `systemctl` reported no failed units.

## Investigating ECTO1

I moved into `/var/www` and found the project directory:

```text
mcskidy@ECTO1-WEB:~$ cd /var/www
mcskidy@ECTO1-WEB:/var/www$ ls -la
total 16
drwxr-xr-x  4 root root 4096 Jul 24 07:54 .
drwxr-xr-x 14 root root 4096 Jul 24 07:53 ..
drwxr-xr-x  2 root root 4096 Jul 24 09:16 ecto1
drwxr-xr-x  2 root root 4096 Jul 24 07:53 html
mcskidy@ECTO1-WEB:/var/www$ cd ecto1
mcskidy@ECTO1-WEB:/var/www/ecto1$ ls -la
total 20
drwxr-xr-x 2 root root 4096 Jul 24 09:16 .
drwxr-xr-x 4 root root 4096 Jul 24 07:54 ..
-rwxr-xr-x 1 root root 2979 Jul 24 09:10 call-ecto1.sh
-rw-r--r-- 1 root root 4046 Jul 24 07:56 index.html
-rw-r--r-- 1 root root  251 Jul 24 08:54 quotes.txt
```

The executable `call-ecto1.sh` contained a keyword rule and the flag in plain text:

```text
mcskidy@ECTO1-WEB:/var/www/ecto1$ cat call-ecto1.sh | grep -i 'thm{' -A2 -B2
    # Prio 1. Flag trigger
    if [[ "$input_lc" =~ (secret|code|password|christmas|xmas|santa|holiday|winter) ]]; then
        echo "Glad you asked, I have something for you: THM{m3rry_chr1stm4s_mcsk1dy}"
        return
    fi
```

I ran the script and used one of its trigger words to confirm the response:

```text
mcskidy@ECTO1-WEB:/var/www/ecto1$ ./call-ecto1.sh
ECTO1 - type a message (Ctrl+C to quit):
give me the secret code
Glad you asked, I have something for you: THM{m3rry_chr1stm4s_mcsk1dy}
```

**Flag:** `THM{m3rry_chr1stm4s_mcsk1dy}`

## Takeaway

Basic host inventory led directly to the forgotten project. The ECTO1 script uses keyword matching and stores the flag in plain text, making both the trigger and its response visible during source inspection.

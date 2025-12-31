

⭐ Level 0 → Level 1

Goal: Connect via SSH and read the password file.

ssh -p 2220 bandit0@bandit.labs.overthewire.org
cat readme

Skills learned: basic SSH, cat, ls.
Next password: [PASSWORD] 


-

⭐ Level 1 → Level 2

Goal: Read a file literally named -.

ssh -p 2220 bandit1@bandit.labs.overthewire.org
ls
cat ./-

Technique: Use ./- to avoid interpreting - as stdin.
Next password: [PASSWORD] 


---

⭐ Level 2 → Level 3

Goal: Read file containing spaces.

ssh -p 2220 bandit2@... 
cat "spaces in this filename"

Technique: Quoting or escaping spaces.
Next password: [PASSWORD] 


---

⭐ Level 3 → Level 4

Goal: Find hidden file in directory.

ssh -p 2220 bandit3@...
cd inhere
ls -a
cat .hidden

Technique: ls -a reveals hidden files.
Next password: [PASSWORD] 


---

⭐ Level 4 → Level 5

Goal: Among many files, find the one that is human-readable.

ssh -p 2220 bandit4@...
cd inhere
file ./*
cat ./-file07

Skills: file helps identify readable files.
Next password: [PASSWORD] 


---

⭐ Level 5 → Level 6

Goal: Find a file under certain properties.

ssh -p 2220 bandit5@...
cd inhere
find . -type f -readable ! -executable -size 1033c
cat path/to/file

Skill: find with multiple filters.
Next password: [PASSWORD] 


---

⭐ Level 6 → Level 7

Goal: Find a file with a specific owner and group.

ssh -p 2220 bandit6@...
find / -user bandit7 -group bandit6 -size 33c 2>/dev/null
cat /var/lib/dpkg/info/bandit7.password

Technique: Searching entire filesystem and filtering errors.
Next password: [PASSWORD] 


---

⭐ Level 7 → Level 8

Goal: Extract a line next to millionth.

ssh -p 2220 bandit7@...
grep "millionth" data.txt

Skill: grep string matching.
Next password: [PASSWORD] 


---

⭐ Level 8 → Level 9

Goal: Find unique lines.

ssh -p 2220 bandit8@...
sort data.txt | uniq -u

Skill: Data sorting + unique filter.
Next password: [PASSWORD] 


---

⭐ Level 9 → Level 10

Goal: Find readable strings.

ssh -p 2220 bandit9@...
strings data.txt | grep '^='

Skill: strings extracts human-readable parts.
Next password: [PASSWORD] 


---

⭐ Level 10 → Level 11

Goal: Decode base64.

ssh -p 2220 bandit10@...
base64 -d data.txt

Skill: Base64 decoding.
Next password: [PASSWORD] 


---

⭐ Level 11 → Level 12

Goal: ROT13 decode.

ssh -p 2220 bandit11@...
tr 'A-Za-z' 'N-ZA-Mn-za-m' < data.txt

Skill: Text translation.
Next password: [PASSWORD] 


---

⭐ Level 12 → Level 13

Goal: Convert hex dump, decompress repeatedly.
Technique: Tools like xxd, gunzip, tar, etc., to reverse encode/compress chains.
Next password: [PASSWORD] 


---

⭐ Level 13 → Level 14

Goal: SSH using private key.

ssh -i sshkey.private -p 2220 bandit14@...

Next password: [PASSWORD] 


---

⭐ Level 14 → Level 15

Goal: Connect to a specific TCP port and read password.
Skill: Basic networking (telnet/netcat) — interactive connection to localhost on given port.
Next password: [PASSWORD] 


---

⭐ Level 15 → Level 16

Goal: SSL connection to localhost.
Skill: openssl s_client -connect localhost:port to retrieve data.
Next password: [PASSWORD] 


---

⭐ Level 16 → Level 17

Goal: Use nmap to find ports/services and connect SSL.
Skill: Port scanning and secure connection.
Next password: [PASSWORD] 


---

⭐ Level 17 → Level 18

Goal: Compare old/new files.

ssh -p 2220 bandit17@... 
diff passwords.old passwords.new

Skill: diff identifies changed lines.
Next password: [PASSWORD] 


---

⭐ Level 18 → Level 19

Goal: Bypass logout script via remote command.

ssh bandit18@... "cat readme"

Skill: Remote SSH execution of commands.
Next password: [PASSWORD] 


---

⭐ Level 19 → Level 20

Goal: Use setuid binary.

./bandit20-do cat /etc/bandit_pass/bandit20

Skill: Understanding SUID permission to run command as another user.
Next password: [PASSWORD] 


---

⭐ Level 20 → Level 21

Goal: Run provided binary that accepts connection + password to pass to next.

Skill: Networking, sockets, listening with netcat/tmux simultaneous processes.
Next password: [PASSWORD] 


---

⭐ Level 21 → Level 22

Goal: Read cron entries.

cat /etc/cron.d/cronjob_bandit22

Skill: Understand scheduled tasks writing password to /tmp.
Next password: [PASSWORD] 


---

⭐ Level 22 → Level 23

Goal: Cron script uses md5 hash to echo password into /tmp.

Skill: Scripting + md5sum usage.
Next password: [PASSWORD] 


---

⭐ Level 23 → Level 24

Goal: Write script to be executed by cron.

Skill: Bash scripting to read root password into tmp.
Next password: [PASSWORD] 


---

⭐ Level 24 → Level 25

Goal: Brute-force numeric pin with network service.

Skill: Looping + netcat brute force.
Next password: [PASSWORD] 


---

⭐ Level 25 → Level 26

Goal: Use non-standard shell to access vim.

Skill: Vim trickery to open another shell and read password file.
Next password: [PASSWORD] 


---

⭐ Level 26 → Level 27

Goal: Escape environment then use setuid to read password.

Skill: Shell escape + privilege execution.
Next password: [PASSWORD] 


---

⭐ Level 27 → Level 28

Goal: Clone git repo, inspect files for password.

Skill: Git clone over SSH.
Next password: [PASSWORD] 


---

⭐ Levels 28 → 29 → 30 → 31

Goal: Use Git history, branches, tags to find passwords.

Skill: Git log, git branch, git show, git tag.
Next passwords: [PASSWORD] 


---

⭐ Level 32 → Level 33

Goal: Escape uppercase shell using variable $0 and read password.

Skill: Special shell variables + cat /etc/bandit_pass.
Next password: [PASSWORD] 


---

⭐ Level 33 → Level 34

Goal: Final level — use any remaining trick (combining learned skills).
Skill: Comprehensive use of SSH/cmds/git.
Next password: THE FINAL PASSWORD 


---

🎓 Skills Gained Across Bandit

Category	Tools / Concepts

File System	ls, cat, hidden files, permissions
Text Processing	grep, sort, uniq, strings, tr
Networking	SSH, netcat, openssl, ports
Scripting	Bash scripting, cron jobs
Version Control	Git clone, log, branches, tags



---

🧾 References

Links to official Bandit levels and walkthroughs used for guidance:

OverTheWire Bandit official description and rules. 

Community walkthrough examples from GitHub & blog posts. 



---

🧡 Contributing

If you find improved solutions or explanations, feel free to fork this repo and submit a PR!


---

📁 LICENSE

This write-up is shared under CC-BY-SA-4.0 unless otherwise specified.


---

Would you like this converted into a GitHub-ready Markdown file with collapsible sections & password placeholders auto-filled? (You can paste your found passwords.)

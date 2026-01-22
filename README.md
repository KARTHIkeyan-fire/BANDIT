

⭐ Level 0 → Level 1

Goal: Connect via SSH and read the password file.

ssh -p 2220 bandit0@bandit.labs.overthewire.org
cat readme

Skills learned: basic SSH, cat, ls.
Next password: [ZjLjTmM6FvvyRnrb2rfNWOZOTa6ip5lf] 


-

⭐ Level 1 → Level 2

Goal: Read a file literally named -.

ssh -p 2220 bandit1@bandit.labs.overthewire.org
ls
cat ./-

Technique: Use ./- to avoid interpreting - as stdin.
Next password: [263JGJPfgU6LtdEvgfWU1XP5yac29mFx] 


---

⭐ Level 2 → Level 3

Goal: Read file containing spaces.

ssh -p 2220 bandit2@... 
cat "spaces in this filename"

Technique: Quoting or escaping spaces.
Next password: [MNk8KNH3Usiio41PRUEoDFPqfxLPlSmx] 


---

⭐ Level 3 → Level 4

Goal: Find hidden file in directory.

ssh -p 2220 bandit3@...
cd inhere
ls -a
cat .hidden

Technique: ls -a reveals hidden files.
Next password: [2WmrDFRmJIq3IPxneAaMGhap0pFhF3NJ] 


---

⭐ Level 4 → Level 5

Goal: Among many files, find the one that is human-readable.

ssh -p 2220 bandit4@...
cd inhere
file ./*
cat ./-file07

Skills: file helps identify readable files.
Next password: [4oQYVPkxZOOEOO5pTW81FB8j8lxXGUQw] 


---

⭐ Level 5 → Level 6

Goal: Find a file under certain properties.

ssh -p 2220 bandit5@...
cd inhere
find . -type f -readable ! -executable -size 1033c
cat path/to/file

Skill: find with multiple filters.
Next password: [HWasnPhtq9AVKe0dmk45nxy20cvUa6EG] 


---

⭐ Level 6 → Level 7

Goal: Find a file with a specific owner and group.

ssh -p 2220 bandit6@...
find / -user bandit7 -group bandit6 -size 33c 2>/dev/null
cat /var/lib/dpkg/info/bandit7.password

Technique: Searching entire filesystem and filtering errors.
Next password: [morbNTDkSW6jIlUc0ymOdMaLnOlFVAaj] 


---

⭐ Level 7 → Level 8

Goal: Extract a line next to millionth.

ssh -p 2220 bandit7@...
grep "millionth" data.txt

Skill: grep string matching.
Next password: [dfwvzFQi4mU0wfNbFOe9RoWskMLg7eEc] 


---

⭐ Level 8 → Level 9

Goal: Find unique lines.

ssh -p 2220 bandit8@...
sort data.txt | uniq -u

Skill: Data sorting + unique filter.
Next password: [4CKMh1JI91bUIZZPXDqGanal4xvAg0JM] 


---

⭐ Level 9 → Level 10

Goal: Find readable strings.

ssh -p 2220 bandit9@...
strings data.txt | grep '^='

Skill: strings extracts human-readable parts.
Next password: [FGUW5ilLVJrxX9kMYMmlN4MgbpfMiqey] 


---

⭐ Level 10 → Level 11

Goal: Decode base64.

ssh -p 2220 bandit10@...
base64 -d data.txt

Skill: Base64 decoding.
Next password: [dtR173fZKb0RRsDFSGsg2RWnpNVj3qRr] 


---

⭐ Level 11 → Level 12

Goal: ROT13 decode.

ssh -p 2220 bandit11@...
tr 'A-Za-z' 'N-ZA-Mn-za-m' < data.txt

Skill: Text translation.
Next password: [7x16WNeHIi5YkIhWsfFIqoognUTyj9Q4] 


---

⭐ Level 12 → Level 13

Goal: Convert hex dump, decompress repeatedly.
Technique: Tools like xxd, gunzip, tar, etc., to reverse encode/compress chains.
Next password: [FO5dwFsc0cbaIiH0h8J2eUks2vdTDwAn] 


---

⭐ Level 13 → Level 14

Goal: SSH using private key.

ssh -i sshkey.private -p 2220 bandit14@...

Next password: [MU4VWeTyJk8ROof1qqmcBPaLh7lDCPvS] 


---

⭐ Level 14 → Level 15

Goal: Connect to a specific TCP port and read password.
Skill: Basic networking (telnet/netcat) — interactive connection to localhost on given port.
Next password: [8xCjnmgoKbGLhHFAZlGE5Tmu4M2tKJQo] 


---

⭐ Level 15 → Level 16

Goal: SSL connection to localhost.
Skill: openssl s_client -connect localhost:port to retrieve data.
Next password: [kSkvUpMQ7lBYyCM4GBPvCvT1BfWRy0Dx] 


---

⭐ Level 16 → Level 17

Goal: Use nmap to find ports/services and connect SSL.
Skill: Port scanning and secure connection.
Next password: [EReVavePLFHtFlFsjn3hyzMlvSuSAcRD] 


---

⭐ Level 17 → Level 18

Goal: Compare old/new files.

ssh -p 2220 bandit17@... 
diff passwords.old passwords.new

Skill: diff identifies changed lines.
Next password: [x2gLTTjFwMOhQ8oWNbMN362QKxfRqGlO] 


---

⭐ Level 18 → Level 19

Goal: Bypass logout script via remote command.

ssh bandit18@... "cat readme"

Skill: Remote SSH execution of commands.
Next password: [cGWpMaKXVwDUNgPAVJbWYuGHVn9zl3j8] 


---

⭐ Level 19 → Level 20

Goal: Use setuid binary.

./bandit20-do cat /etc/bandit_pass/bandit20

Skill: Understanding SUID permission to run command as another user.
Next password: [0qXahG8ZjOVMN9Ghs7iOWsCfZyXOUbYO] 


---

⭐ Level 20 → Level 21

Goal: Run provided binary that accepts connection + password to pass to next.

Skill: Networking, sockets, listening with netcat/tmux simultaneous processes.
Next password: [EeoULMCra2q0dSkYj561DX7s1CpBuOBt] 


---

⭐ Level 21 → Level 22

Goal: Read cron entries.

cat /etc/cron.d/cronjob_bandit22

Skill: Understand scheduled tasks writing password to /tmp.
Next password: [tRae0UfB9v0UzbCdn9cY0gQnds9GF58Q] 


---

⭐ Level 22 → Level 23

Goal: Cron script uses md5 hash to echo password into /tmp.

Skill: Scripting + md5sum usage.
Next password: [0Zf11ioIjMVN551jX3CmStKLYqjk54Ga] 


---

⭐ Level 23 → Level 24

Goal: Write script to be executed by cron.

Skill: Bash scripting to read root password into tmp.
Next password: [gb8KRRCsshuZXI0tUuR6ypOFjiZbf3G8] 


---

⭐ Level 24 → Level 25

Goal: Brute-force numeric pin with network service.

Skill: Looping + netcat brute force.
Next password: [iCi86ttT4KSNe1armKiwbQNmB3YJP3q4] 


---

⭐ Level 25 → Level 26

Goal: Use non-standard shell to access vim.

Skill: Vim trickery to open another shell and read password file.
Next password: [s0773xxkk0MXfdqOfPRVr9L3jJBUOgCZ] 


---

⭐ Level 26 → Level 27

Goal: Escape environment then use setuid to read password.

Skill: Shell escape + privilege execution.
Next password: [upsNCc7vzaRDx6oZC6GiR6ERwe1MowGB] 


---

⭐ Level 27 → Level 28

Goal: Clone git repo, inspect files for password.

Skill: Git clone over SSH.
Next password: [Yz9IpL0sBcCeuG7m9uQFt8ZNpS4HZRcN] 


---

⭐ Levels 28 → 29 → 30 → 31

Goal: Use Git history, branches, tags to find passwords.

Skill: Git log, git branch, git show, git tag.
Next passwords: [4pT1t5DENaYuqnqvadYs1oE4QLCdjmJ7]
                [qp30ex3VLz5MDG1n91YowTv4Q8l7CDZL]
                [fb5S2xb7bRyFmAvQYQGEqsbhVyJqhnDy]
                [3O9RfhqyAlVBEZpVb6LYStshZoqoSx5K]

---

⭐ Level 32 → Level 33

Goal: Escape uppercase shell using variable $0 and read password.

Skill: Special shell variables + cat /etc/bandit_pass.
Next password: [tQdtbs5D5i2vJwkO8mEyYEyTL8izoeJ0] 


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

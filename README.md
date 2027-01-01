# Network-triage-agent
This Agent will identify potential harmful lateral movement on a Lateral Movement Hunter

A Python threat-hunting tool that finds downloaded files that were renamed and moved between computers, spots ransomware-like behavior, and isolates flagged files until a person reviews them.

This is a learning project for lab use. It is not antivirus and does not replace security products.

The problem

Attackers often download a tool, give it an ordinary-looking name such as svchost.exe, and copy it to other machines. Searching by file name misses this. This project tracks files by their SHA-256 hash, which stays the same when a file is renamed.

How it works

Step	Script	What it does
1. Collect	collector.py	Scans a lab folder and logs downloads, renames, and changes
2. Detect	lateral_hunt.py	Links file, logon, and network logs, then scores suspicious activity from 0 to 100
3. Review	review.py	Isolates flagged files and opens a window where a person decides on each one

Each finding can show the origin address, account, logon ID, source and destination IPs and ports, file hash, and the reasons it was flagged. Details depend on which logs are supplied.

What it detects

Behavior	MITRE ATT&CK
Downloaded file later seen on another host	T1105, T1570
Renamed file, or a vague name	T1036, T1036.003
Windows system name in the wrong folder	T1036.005
File content that does not match its extension	T1036.008
File-sharing or remote-access traffic not on the approved list	T1021
One program rapidly changing many files	T1486
Commands that delete backups or disable recovery	T1490

Quick start

Requires Python 3.9 or later. The review window also needs Tkinter (on Kali: sudo apt install python3-tk). Keep all three scripts in the same folder.

Demo with fake logs

python3 lateral_hunt.py demo sample_logs
python3 lateral_hunt.py hunt sample_logs

The demo contains a simulated attack plus harmless activity: an approved software deployment, a backup job, and bulk photo renaming. It should flag the attack and ignore the rest.

Practice with harmless lab files

mkdir -p ~/lab/Downloads ~/lab/docs
echo "MZ test" > ~/lab/Downloads/toolkit.exe
python3 collector.py ~/lab --out lab_logs --downloads ~/lab/Downloads
mv ~/lab/Downloads/toolkit.exe ~/lab/docs/svchost.exe
python3 collector.py ~/lab --out lab_logs --downloads ~/lab/Downloads
python3 lateral_hunt.py hunt lab_logs
python3 review.py findings.csv --root ~/lab

Safety design

• Human in the loop: only a person can mark a file safe and restore it.
• Limited reach: only files inside the chosen lab folder, on the current computer, can be isolated.
• Hash check first: a file that changed after it was flagged is not moved.
• Nothing is deleted: isolated files are held read-only under a harmless name.
• Audit log: each isolation and decision is recorded with the time and reviewer.

Known limitations

• Editing or zipping a file changes its hash and breaks the trail.
• Files with no download record are not tracked for lateral movement.
• Slow encryption can stay under the ransomware threshold.
• Activity over approved paths scores lower, so misuse of them could be missed.
• Logon IDs identify an account session, not the person using it.
• The collector cannot see logon IDs or network traffic; those logs must be added separately.
• The ransomware check needs a separate process_activity.csv log.
• Isolating a file does not stop a copy that is already running.
• Tested on Linux with fake data and harmless files; not yet tested on Windows.

Roadmap

☐︎ Import Windows, Sysmon, and Wireshark logs
☐︎ AI-assisted triage: read-only, evidence-linked, with human approval
☐︎ Logic bomb indicators, such as unusual scheduled tasks
☐︎ Windows testing

Responsible use

Use only on systems you own or have written permission to test. Do not upload real logs, patient data, or government data to this repository.

How it was built

I defined the detection goals and requirements, and developed the code with the help of Claude, an AI coding assistant.

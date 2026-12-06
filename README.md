





## Troubleshooting and Problem Resolution
During workspace configuration, I encountered the following Linux errors:

| Error | Resolution |
|---|---|
| No such file or directory | Created the missing directories using `mkdir -p`. |

| Too many arguments | Corrected command syntax by executing `cd` and `ls` separately. |
Verified the corrected directory structure using `pwd` and `ls`.

These exercises strengthened my Linux troubleshooting and command-line skills.


## Lab Objectives
- Configure a virtualized digital forensic environment.
- Establish bidirectional file sharing between Windows and Linux.
- Develop an organized forensic investigation workspace.
- Perform Linux-based file and evidence analysis.
- Generate SHA-256 hashes to establish an evidence integrity baseline.
- Extract file metadata using ExifTool.
- Examine binary files using GNU Strings.

## Tools and Technologies
| Tool | Purpose |
|---|---|
| VMware Workstation | Virtualization |
| SANS SIFT Workstation | Digital forensic investigation environment |
| Ubuntu 22.04.2 LTS | Linux operating system |
| ExifTool 12.40 | Metadata extraction |
| GNU Strings 2.38 | Readable text extraction from binary files |
| SHA-256 | Evidence integrity verification |
| Linux CLI | File management and analysis |

## 1. Forensic Environment Configuration
Configured SANS SIFT Workstation within VMware and verified the operating system, user account, network connectivity, and system configuration.
Established a shared directory between the Windows host and the SIFT virtual machine to support file transfers.
![SIFT Environment](Screenshots/01-SIFT-and-Shared-Folder-Setup.png.png)

## 2. Forensic Workspace and Evidence Organization
Created a structured workspace to separate evidence, analysis results, screenshots, and reports.
Directory structure:
    CYT215-Lab1/
    ├── evidence/
    ├── analysis/
    ├── screenshots/
    └── reports/

Commands used:
    mkdir -p ~/CYT215-Lab1/{evidence,analysis,screenshots,reports}
    cd ~/CYT215-Lab1/evidence
    pwd
    ls -l
This structure supports organized and repeatable forensic workflows.

## 3. Linux-Based Evidence Analysis
Created a simulated evidence file and examined its contents, size, and file type using Linux command-line utilities.
Commands used:
    echo "This is a sample forensic evidence file." > sample.txt
    ls -lh
    cat sample.txt
    file sample.txt
    sha256sum sample.txt

### Findings
- File name: sample.txt
- File size: 41 bytes
- File type: ASCII text
- Successfully generated a SHA-256 hash.
Cryptographic hashing provides a baseline for subsequent evidence integrity verification.
![Workspace and Hashing](Screenshots/02-Forensic-Workspace-and-Hashing.png.png)

## 4. Metadata Analysis Using ExifTool
Used ExifTool to extract metadata from the simulated evidence file.
Commands used:
    exiftool -ver
    exiftool sample.txt

### Findings
- ExifTool version: 12.40
- File size: 41 bytes
- File type: TXT
- MIME type: text/plain
- Encoding: US-ASCII
- Line count: 1
- Word count: 7
- File modification and access timestamps identified.
- File permissions successfully extracted.
Metadata analysis helps forensic investigators understand file attributes and establish investigative timelines.
![ExifTool Metadata Analysis](Screenshots/03-ExifTool-Metadata-Analysis.png.png)


## 5. Binary File Analysis Using GNU Strings
Used GNU Strings to extract readable text from a sample text file and a standard Linux executable.
Commands used:
    strings --version
    strings sample.txt
    strings /bin/ls | head -20

### Findings
- GNU Strings version: 2.38
- Successfully extracted readable text from sample.txt.
- Identified library references and function names within the Linux executable.
- Demonstrated basic static binary examination without executing the target binary.
Strings can assist investigators in identifying embedded text, suspicious URLs, file paths, and other potential indicators during malware analysis.
![Strings Binary Analysis](Screenshots/04-Strings-Binary-Analysis.png.png)

## 6. Bidirectional File Sharing Verification
Created a test file within SIFT and accessed it from the Windows host. Modified the file in Windows and verified the updated contents from SIFT.
This demonstrated successful bidirectional file sharing between the host and virtual machine.
![Bidirectional File Sharing](Screenshots/05-Bidirectional-File-Sharing.png.png)


## 7. Troubleshooting and Problem Resolution
During workspace configuration, I encountered the following Linux errors:

| Error | Resolution |
|---|---|
| No such file or directory | Created the missing directories using mkdir -p. |
| Too many arguments | Corrected command syntax by executing cd and ls separately. |
Verified the corrected directory structure using pwd and ls.
These exercises strengthened my Linux troubleshooting and command-line skills.

## Technical Skills Demonstrated
- Digital Forensics and Incident Response (DFIR)
- Linux command-line administration
- Virtual machine configuration
- Digital evidence organization
- Cryptographic hashing
- Evidence integrity fundamentals
- File metadata analysis
- Static binary examination
- Technical troubleshooting
- Security documentation

## Learning Outcomes
Through this project, I developed practical experience configuring a forensic investigation environment, organizing simulated digital evidence, examining file attributes, generating cryptographic hashes, and using forensic utilities.

This project establishes a foundation for more advanced investigations involving disk imaging, network traffic analysis, memory forensics, malware analysis, and incident response.

## Academic Background
- Institution: Seneca Polytechnic
- Program: Cybersecurity and Threat Management
- Course: IT Forensics (CYT215)
- Project recreated for professional portfolio: December 2026

## Disclaimer
This project was conducted in a controlled educational environment using simulated evidence and standard Linux system files for cybersecurity learning and professional development.

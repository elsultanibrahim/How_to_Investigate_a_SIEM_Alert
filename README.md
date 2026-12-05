# From Phishing Alert to Host Forensics

A plain-English, end-to-end walkthrough of investigating a deceptive phishing email (`EventID: 257`)—starting with case setup, checking the email and attachment, following network/proxy logs, and looking inside the infected machine.

## Investigation Flow

### 1. Claiming the Alert & Starting the Playbook
- Claim the alert so it moves into your active investigation queue, create a case, and launch the playbook checklist.
- Keep the playbook open on one tab and alert details on another while jotting down key clues as you go.
- **Key alert details:**
  - **Type:** `Exchange`
  - **Generated:** `May, 13, 2024, 09:22 AM`
  - **SMTP Address:** `103.80.134.63`
  - **From:** `free@coffeeshooop.com`
  - **To:** `Felix@letsdefend.io`

### 2. Checking the Email & Attachment
- Look up the message in email security, inspect links/attachments safely (never open suspicious files directly on a normal machine; test in an isolated sandbox, where zip test files often use `infected` as the password), check if it was delivered (`Allowed`), and remove harmful emails from the inbox.
- **Email findings:**
  - **Attachment:** `free-coffee.zip`
  - **Subject:** `Free Coffee Voucher`
  - **Sent Time:** `May, 13, 2024, 09:22 AM`

### 3. Following Logs & C2 Traffic
- Find the target host's IP (`Felix` -> `172.16.20.151`), search logs for its activity, and check suspicious addresses in threat lookup tools.
- **Network & log findings:**
  - **Host IP:** `172.16.20.151`
  - **Malicious file download time:** `May, 13, 2024, 12:59 PM` (`chrome.exe` downloading `free-coffee.zip`)
  - **C2 Address:** `37.120.233.226`
  - **Process talking to C2:** `Coffee.exe`
  - **Communication Port:** `3451`

### 4. Looking Inside the Host & Isolating It
- Inspect processes, parent/child relationships, file hashes, commands, and browser history—then isolate the machine fast to stop data theft or spread across the network.
- **Host findings:**
  - **`Coffee.exe` PID:** `6697`
  - **Image Hash:** `CD903AD2211CF7D166646D75E57FB866000F4A3887085EC759929BE2FD81D334`
  - **`cmd.exe` child processes:** `7`

## Disclaimer
Created for educational and hands-on security practice in a simulated environment.
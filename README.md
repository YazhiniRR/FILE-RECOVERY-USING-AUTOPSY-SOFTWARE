# FILE-RECOVERY-USING-AUTOPSY-SOFTWARE
# NAME : YAZHINI R R
# REG NO : 212224100063
# DATE : 29.11.2026

## AIM
To use **Autopsy Digital Forensics Tool** to retrieve deleted files from a disk image.

---

## REQUIREMENTS
- **Operating System**: Windows 10/11, macOS, or Linux
- **Tool**: [Autopsy Digital Forensics](https://www.autopsy.com/)  
- **Test Data**: Disk image file (`disk.dd`, `disk.img`, `.E01`)

---

## ARCHITECTURE DIAGRAM
```mermaid
flowchart TD
    A[Disk Image / Physical Drive] --> B[Install Autopsy]
    B --> C[Create New Case in Autopsy]
    C --> D[Add Data Source: Disk Image]
    D --> E["Run File System & Data Recovery Modules"]
    E --> F[Locate Deleted Files in Results]
    F --> G[Recover and Export Deleted Files]
```
## DESIGN STEPS:
### Step 1:
Open Autopsy and create a new case with appropriate case details.

### Step 2:
Add a disk image as a data source and let Autopsy analyze the content.

### Step 3:
Navigate to the "Deleted Files" section in Autopsy and examine or recover the deleted files.

## PROGRAM:
### Install Autopsy
```bash
# Download Autopsy from:
# https://www.autopsy.com/
# Install following the setup wizard.
```
### Create a New Case
```
# File → New Case
# Enter Case Name: Deleted_File_Recovery
# Choose Base Directory: C:\Cases\Deleted_File_Recovery
# Click Finish
```
### Add Disk Image
```
# Add Data Source → Disk Image or VM File
# Browse to: C:\forensics\disk.dd
# Click Next
```
### Run Ingest Modules
```# Select:
# - File System Analysis
# - Keyword Search (optional)
# - Data Recovery / Carving
# Click Finish
```
### Locate Deleted Files
```
# Navigate to 'Deleted Files' section in the tree view
# Review metadata (size, hash, timestamps)
```
### Export Deleted Files
```
# Right-click → Extract File(s)
# Save to: C:\forensics\Recovered_Files\
```

## OUTPUT:
Recovered Deleted File List and Details
<img width="990" height="672" alt="Screenshot 2026-08-27 115222" src="https://github.com/user-attachments/assets/f1d5e968-9a13-43a9-b50c-2d9eba09fd9f" />
<img width="1917" height="1198" alt="Screenshot 2026-08-27 115240" src="https://github.com/user-attachments/assets/324ab079-289e-4fec-9ff4-579ecb1d6206" />
<img width="1103" height="736" alt="Screenshot 2026-08-27 115314" src="https://github.com/user-attachments/assets/f485e757-cbbd-438b-a9c7-522df2bf208c" />
<img width="1287" height="841" alt="Screenshot 2026-08-27 115337" src="https://github.com/user-attachments/assets/42313184-7093-4e73-9b76-105a535b4c51" />
<img width="1917" height="1192" alt="Screenshot 2026-08-27 115430" src="https://github.com/user-attachments/assets/33f9650d-afce-486b-982f-ca5300adcb89" />
<img width="1917" height="1198" alt="Screenshot 2026-08-27 115504" src="https://github.com/user-attachments/assets/d85e17df-a2e2-47da-a5a4-9fa350140d46" />
<img width="1917" height="1198" alt="image" src="https://github.com/user-attachments/assets/826b53ab-ad52-41e2-879e-9e47fdd4184c" />
<img width="1917" height="1198" alt="Screenshot 2026-08-31 135619" src="https://github.com/user-attachments/assets/5d246983-4081-4d73-b9a2-bfd8b296fb1d" />
<img width="1917" height="1198" alt="Screenshot 2026-08-31 135637" src="https://github.com/user-attachments/assets/9d1fb002-383c-4544-9fca-f93a65e1baec" />

## RESULT:
Deleted files were successfully retrieved and analyzed using Autopsy.

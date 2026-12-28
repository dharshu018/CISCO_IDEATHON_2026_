# Day 4 – Command line practice
Use your own practice folder and follow lab rules.
Open terminal inside CiscoWeek1Practice if supported by your file manager.

## Windows PowerShell
```powershell
Get-Location
Get-ChildItem
New-Item -ItemType Directory -Name Practice
Set-Location Practice
New-Item -ItemType File -Name notes.txt
Get-ChildItem
Set-Location ..
```

## macOS/Linux
```bash
pwd
ls
mkdir Practice
cd Practice
touch notes.txt
ls
cd ..
```

## Results
| Test | Expected result | Actual result |
|---|---|---|
| Show current directory | Path displayed | |
| List files | Contents displayed | |
| Create folder | Practice folder created | |
| Enter folder | Current directory changes | |
| Create file | notes.txt created | |
| Return | Parent folder reached | |

Reflection:
Screenshot filename:

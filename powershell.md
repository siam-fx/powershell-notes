# PowerShell Commands

## Show Current Directory
```powershell
Get-Location
```

## List Files and Folders
```powershell
Get-ChildItem
```

## Change Directory
```powershell
Set-Location Desktop
```

## Create Folder
```powershell
New-Item -ItemType Directory TestFolder
```

## Create File
```powershell
New-Item file.txt
```

## Copy File
```powershell
Copy-Item file.txt backup.txt
```

## Move File
```powershell
Move-Item file.txt FolderName
```

## Delete File
```powershell
Remove-Item file.txt
```

## Show Current User
```powershell
whoami
```

## Computer Information
```powershell
Get-ComputerInfo
```

## Running Processes
```powershell
Get-Process
```

## Stop Process
```powershell
Stop-Process -Id 1234
```

## Running Services
```powershell
Get-Service
```

## IP Configuration
```powershell
Get-NetIPAddress
```

## Network Connections
```powershell
Get-NetTCPConnection
```

## Ping
```powershell
Test-Connection google.com
```

## View WiFi Profiles
```powershell
netsh wlan show profiles
```

## View Command History
```powershell
Get-History
```

## Clear Screen
```powershell
Clear-Host
```

## Help
```powershell
Get-Help
```

## Help for a Command
```powershell
Get-Help Get-Process
```
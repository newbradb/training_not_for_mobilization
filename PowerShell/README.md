# Commands

create the directory :  
```powershell
New-Item -ItemType Directory -Path "C:\Temp\Reports"
```
move the directory : 
```powershell
Move-Item "C:\Temp\Reports" "D:\Archive"
```
rename the directory : 
```powershell
Rename-Item "C:\Temp\Reports" "OldReports"
```

# Onliners

```powershell
Get-NetAdapter | Select-Object Name, Status, LinkSpeed, MacAddress
```

# Network 
information about wifi :
```powershell
netsh wlan show interfaces
```
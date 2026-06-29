# Processess

```powershell
Get-Process -Name whatever | Select-Object Id, ProcessName
Stop-Process -Id <PID> -Force
Stop-Process -Id 1234 -Force

Get-Process -Name powershell | Where-Object { $_.StartInfo.UserName -like "*mike*" } | Stop-Process -Force
```

# Scripting

Enable powershell history
```powershell
Set-PSReadLineOption -PredictionViewStyle ListView
```
- Create a secure password stored in "C:\Users\adminTest\password_myWebAppABC.txt". 
```powershell
$PasswordPath = "C:\Users\adminTest"
Read-Host -AsSecureString | ConvertFrom-SecureString | Out-File ($PasswordPath + "\password_myWebAppABC.txt")

# Retrive it
$Password = Get-Content ($PasswordPath + "\password_myWebAppABC.txt") | ConvertTo-SecureString
```

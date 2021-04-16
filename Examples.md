The following example code can be used to see how the function operates. All samples assume you've already installed and imported the module into your session.

# Import-LogSloth

```
# Import Log Data from File
$log = Import-LogSloth -LogFile C:\windows\ccm\logs\execmgr.log

# Show Resulting Log in GridView
$log.LogData | Out-GridView

# Show what type of log was detected
Write-Output "The log file is a(n) $($log.LogType) log"

# Export the original log data back out to another file
$log.LogDataRaw | Out-File $env:temp\RawLog.txt
```

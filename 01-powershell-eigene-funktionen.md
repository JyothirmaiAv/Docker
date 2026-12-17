# Eigene Funktionen/Aliase in Powershell und History

`$PROFILE  | select-object * | more` zeigt an, in welchen Dateien permanente eigene Funktionen/Aliase dauerhaft eingetragen werden.

In `$PROFILE.CurrentUserCurrentHost` liegen die Einstellungen des aktuellen Benutzers.

Dort beispielsweise eintragen:

```ps1
# Source - https://superuser.com/a/1509327
# Posted by Adam Wemlinger, modified by community. See post 'Timeline' for change history
# Retrieved 2026-12-17, License - CC BY-SA 4.0

function hist { 
  $find = $args; 
  Write-Host "Finding in full history using {`$_ -like `"*$find*`"}"; 
  Get-Content (Get-PSReadlineOption).HistorySavePath | ? {$_ -like "*$find*"} | Get-Unique | more 
}

# https://www.reddit.com/r/PowerShell/s/TJBibV8wK9
# 
# ovdeathiam, 2022
 
Function Get-PSHistory { 
    [CmdletBinding()]
    param (
        [Parameter()]
        [regex]$Pattern
    )

    (
        Get-PSReadLineOption |
        Get-Content -Path { $_.HistorySavePath } -Raw
    ) -split "(?<=[^``]`n)" -replace "```n","`n" |
    Get-Unique |
    Where-Object {
        $_ -match "$Pattern" -and
        $_
    } |
    ForEach-Object {
        [PSCustomObject]@{
            Id          = ++$i
            CommandLine = $_
        }
    }
}
```

Beispielverwendung, die letzten 10 Einträge ohne automatische Zeilenumbrüche: `Get-PSHistory | Select-Object -Last 10 | Format-Table -Wrap`
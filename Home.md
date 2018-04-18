# **What is AdvancedLog?**

AdvancedLog for PowerShell is an easy, abstract command-set to implement Logging-Features to your powershell-scripts. Without reinventing the wheel again and again. 

**# What you can do with it? **

## Standard-Messages
`Write-Log –Message "Standard-Messages" –Type Info`
 

## Warning-Messages
`Write-Log –Message "Warning-Messages" –Type Warning`
 

## Error-Messages
Write-Log –Message "Error-Messages" –Type Error
 

## Color-Tags
`Write-Log -Message "ColorTags: <black>Black</black>, <blue>Blue</blue>, <cyan>Cyan</cyan>, <darkblue>DarkBlue</darkblue>, <darkcyan>DarkCyan</darkcyan>, <darkgray>DarkGray</darkgray>, <darkgreen>DarkGreen</darkgreen>, <darkmagenta>DarkMagenta</darkmagenta>, <darkred>DarkRed</darkred>, <darkyellow>DarkYellow</darkyellow>, <darkgreen>DarkGreen</darkgreen>, <gray>Gray</gray>, <green>Green</green>, <magenta>Magenta</magenta>, <red>Red</red>, <white>White</white>, <yellow>Yellow</yellow>" -Type Info`
 

## Pipe-Parameter
`Ping 127.0.0.1 | Write-Log`
 

## Fill-Line
`Ping 127.0.0.1 | Write-Log -FillLine`
 
 
## Indent 
`write-log -Message "Submessage" -Indent 5`


## Live-Output
`Ping 127.0.0.1 | Write-Log -Live`


## LogFile
`Ping 127.0.0.1 | Write-Log -Live -LogFile "c:\temp\test.log"`


## EventLogging (only Windows)
`Ping 127.0.0.1 | Write-Log -WriteEventLog -EventLogName "Test" -EventLogSource "AdvancedLog" `


## Combinations and more


# **Further features planed**

* Streamoutput (direct output from the message-streams)
* Customizable output and graphical styling with dingbat-font


1.
Get-EventLog -LogName Security | Where-Object { $_.InstanceId -eq 4624 -or $_.InstanceId -eq 4634 }

![1](https://github.com/user-attachments/assets/c4ef27eb-d144-4046-af03-727117a0e9a8)

2.

    function Get-LogonLogoffEvents {
        param (
            [int]$Days = 14  # Input variable for the number of days (default is 14 days)
        )

        $eventsArray = @()
        $startTime = (Get-Date).AddDays(-$Days)
        $eventLogs = Get-EventLog -LogName Security | Where-Object { 
            ($_.InstanceId -eq 4624 -or $_.InstanceId -eq 4634) -and $_.TimeGenerated -ge $startTime
        }

        foreach ($log in $eventLogs) {
            $timeGenerated = $log.TimeGenerated
            $instanceId = $log.InstanceId
            $replacementStrings = $log.ReplacementStrings

            $eventType = if ($instanceId -eq 4624) { "Logon" } else { "Logoff" }

            if ($replacementStrings.Count -ge 6 -and $replacementStrings[5]) {
                try {
                   $userSid = $replacementStrings[5]
                   $sidObject = New-Object System.Security.Principal.SecurityIdentifier($userSid)
                   $userName = $sidObject.Translate([System.Security.Principal.NTAccount]).Value
                } catch {
                    $userName = "Unknown"
                }
            } else {
                $userName = "Unknown"
            }

            $eventObject = [pscustomobject]@{
                Time  = $timeGenerated
                Id    = $instanceId
                Event = $eventType
                User  = $userName
            }
    
            $eventsArray += $eventObject
        }

        return $eventsArray | Sort-Object Time
    }

    $logonLogoffEvents = Get-LogonLogoffEvents -Days 7 }
 
    $logonLogoffEvents | Format-Table -AutoSize


3.

	function Get-ComputerStartShutdownEvents {
	    param (
	        [int]$Days = 14  # Input variable for the number of days (default is 14 days)
	    )
	    $eventsArray = @()
	
	    $startTime = (Get-Date).AddDays(-$Days)
	    $eventLogs = Get-EventLog -LogName System | Where-Object { 
	        ($_.InstanceId -eq 6005 -or $_.InstanceId -eq 6006) -and $_.TimeGenerated -ge $startTime
	    }

	    foreach ($log in $eventLogs) {
	        $timeGenerated = $log.TimeGenerated
	        $instanceId = $log.InstanceId
	        $eventType = if ($instanceId -eq 6005) { "Start" } else { "Shutdown" }
	        $userName = if ($eventType -eq "Shutdown") { "System" } else { "N/A" }
	        $eventObject = [pscustomobject]@{
	            Time  = $timeGenerated
	    	    Id    = $instanceId
	     	    Event = $eventType
	    	    User  = $userName
	        }
	 	$eventsArray += $eventObject
		}
		return $eventsArray | Sort-Object Time
	}

	$computerEvents = Get-ComputerStartShutdownEvents -Days 7
	$computerEvents | Format-Table -AutoSize

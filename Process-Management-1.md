# Script 1:

    $processes = Get-Process | Where-Object { $_.ProcessName -like 'C*' }

    $processes | Select-Object Id, ProcessName | Format-Table -AutoSize
![1](https://github.com/user-attachments/assets/f1218c41-de85-4748-8469-4ec63ca1d20c)

# Script 2:

    $processes = Get-WmiObject Win32_Process | Where-Object {

        $_.ExecutablePath -and $_.ExecutablePath -notlike '*system32*' 

    }

    $processes | Select-Object ProcessId, Name, ExecutablePath | Format-Table -AutoSize`

![2](https://github.com/user-attachments/assets/36d43992-af09-4fa0-bebf-45c916afe6c3)

# Script 3:

    $outputFile = "C:\stopped_services.csv"

    $stoppedServices = Get-Service | Where-Object { $_.Status -eq 'Stopped' } | Sort-Object Name | Select-Object Name, Status

    $stoppedServices | Export-Csv -Path $outputFile -NoTypeInformation

    ## Write-Host "Stopped services list has been saved to $outputFile"

[stopped_services.csv](https://github.com/user-attachments/files/17077720/stopped_services.csv)

# Script 4:

    $chromeProcess = Get-Process -Name chrome -ErrorAction SilentlyContinue

    if ($chromeProcess) {
        Write-Host "Google Chrome is running. Stopping all instances..."
        Stop-Process -Name chrome -Force
        Write-Host "All instances of Google Chrome have been stopped."
    } else {

        Write-Host "Google Chrome is not running. Starting Chrome and navigating to Champlain.edu..."
        Start-Process "chrome.exe" "https://www.champlain.edu"
        Write-Host "Google Chrome has been started and directed to Champlain.edu."
    }
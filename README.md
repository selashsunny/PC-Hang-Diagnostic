# PC Hang Diagnostic

### Download Run Command ###
```
irm https://raw.githubusercontent.com/selashsunny/PC-Hang-Diagnostic/main/PC_Hang_Diagnostic.ps1 | iex
```

A PowerShell tool that scans a Windows PC for common causes of freezes and hangs, then saves the results as a single, self-contained HTML report.

![Platform](https://img.shields.io/badge/platform-Windows-blue)
![PowerShell](https://img.shields.io/badge/PowerShell-5.1%2B-5391FE)
![Output](https://img.shields.io/badge/output-HTML-orange)

## Overview

When a PC hangs, the cause could be RAM pressure, a failing disk, a bad driver, or a runaway process. PC Hang Diagnostic checks all of these in one run. It flags likely problems with a severity level and a recommended fix, and saves the full results in a report you can open in any browser.

Everything runs locally. The report is created on the PC itself and nothing is uploaded anywhere.

## Features

- **Automatic analysis** with CRITICAL / WARNING / INFO findings and recommendations
- **15 checks** covering hardware, Windows, and software:
  - System information (OS, CPU, BIOS, manufacturer, model)
  - RAM (installed, usage, available, module details)
  - CPU usage (sampled over 3 seconds)
  - System uptime and last boot time
  - Disk space (flags drives under 20% or 10% free)
  - Disk health (SMART failure prediction)
  - Devices with driver or configuration errors
  - System and Application event logs (errors and warnings, last 7 days)
  - Critical system events
  - Top 30 processes by memory use
  - Startup programs
  - Running services
  - Page file usage
  - Crash dumps (Minidump and MEMORY.DMP)
  - Network adapters (IP, gateway, DNS, speed)
  - Temperature sensors
- **Interactive HTML report** with collapsible sections, Expand/Collapse All, and print support
- Report opens automatically when the scan finishes

## Requirements

- Windows 7 / 8 / 8.1 / 10 / 11
- PowerShell 5.1 or later (included with Windows 10/11; Windows 7 and 8 need [Windows Management Framework 5.1](https://www.microsoft.com/download/details.aspx?id=54616))
- Administrator rights recommended, since event logs, SMART status, and some hardware data may be incomplete without them
- Internet access only if you use the direct run command

## Quick Start

### Option 1: Run directly (no download)

Open PowerShell **as administrator** and run:

```powershell
irm https://raw.githubusercontent.com/selashsunny/PC-Hang-Diagnostic/main/PC_Hang_Diagnostic.ps1 | iex
```

The script runs from memory and no file is saved, which usually avoids execution policy and "blocked file" problems.

**Older PCs (Windows 7 / 8):**

```powershell
[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; iex (New-Object Net.WebClient).DownloadString('https://raw.githubusercontent.com/selashsunny/PC-Hang-Diagnostic/main/PC_Hang_Diagnostic.ps1')
```

> Always review a script before running it from the internet. You can read the source [here](https://github.com/selashsunny/PC-Hang-Diagnostic/blob/main/PC_Hang_Diagnostic.ps1).

### Option 2: Download and run

1. [Download the ZIP](https://github.com/selashsunny/PC-Hang-Diagnostic/archive/refs/heads/main.zip) and **extract** it. Don't run it from inside the ZIP.
2. Right-click **`Run.bat`** and choose **Run as administrator**.
3. Wait for the 15 steps to finish. The report opens in your browser.

Or clone the repository:

```powershell
git clone https://github.com/selashsunny/PC-Hang-Diagnostic.git
cd PC-Hang-Diagnostic
```

### Option 3: Manual PowerShell

Open PowerShell **as administrator**, go to the extracted folder, and run:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\PC_Hang_Diagnostic.ps1
```

> **Tip:** For the best results, run the tool soon after the PC hangs, or while it is slow.

## Output

The report is saved to your Desktop:

```
PC_Hang_Diagnostic_<COMPUTERNAME>_<yyyyMMdd_HHmmss>.html
```

It starts with **Automatic Diagnostic Findings**, followed by the detailed sections listed above. It is a single file, so it can be emailed or attached to a support ticket.

### Automatic findings

| Area | Triggers |
|------|----------|
| RAM | Usage ≥ 80% (warning), ≥ 90% (critical) |
| CPU | Usage ≥ 80% (warning), ≥ 90% (critical) |
| Disk space | Free space < 20% (warning), < 10% (critical) |
| Disk health | SMART predictive failure |
| Drivers / devices | Any device reporting a configuration error |
| Event logs | More than 10 errors in the last 7 days (System or Application) |
| Uptime | Running 7+ days without a restart |
| Page file | Usage ≥ 90% |

## Privacy

The report includes details such as computer name, username, disk serial numbers, MAC addresses, IP addresses, and installed software. Review it before sharing it publicly.

## Troubleshooting

### Script is blocked or "running scripts is disabled"

Try these in order:

1. **Use the direct run command** from Option 1. It avoids saving a file, so most blocking doesn't apply.
2. **Unblock the files** if you downloaded the ZIP. Files from a downloaded ZIP are marked as blocked by Windows.

   ```powershell
   Get-ChildItem -Path . -Recurse | Unblock-File
   ```

3. **Use `Run.bat`** (right-click, then Run as administrator) or the `-ExecutionPolicy Bypass` command from Option 3.
4. **Check for Group Policy.** Run `Get-ExecutionPolicy -List`. If `MachinePolicy` or `UserPolicy` has a value, your organization enforces the policy and the bypass is ignored. Ask your IT administrator to allow the script, or run it on another PC.

### Direct run command fails

| Problem | Solution |
|---------|----------|
| 404 error | Check the file name and branch in the URL (`PC_Hang_Diagnostic.ps1` on `main`) |
| TLS / secure channel error | Use the Windows 7 / 8 command, which enables TLS 1.2 |
| Download blocked | Your network, proxy, or antivirus may block it. Use Option 2 instead. |

### Other issues

| Problem | Solution |
|---------|----------|
| Empty event log or disk health sections | Run as administrator |
| Temperature sensors empty | Many PCs don't expose temperatures through Windows. This is normal. |
| Disk health shows "Unknown" | The drive or controller doesn't report SMART data to Windows |
| Script won't run on Windows 7 | Install PowerShell 5.1 (see Requirements) |
| Antivirus warning | Review the script source, then allow it if you trust it |

## Contributing

1. Fork the repo
2. Create a branch (`git checkout -b feature/your-feature`)
3. Commit your changes
4. Open a pull request

## License

Distributed under the MIT License. See `LICENSE` for details.

## Author

Created by [Selash Sunny](https://github.com/selashsunny)

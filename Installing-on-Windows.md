**Note**: These instructions are for Windows Powershell, which should be included in Windows 8+. If using older versions of Windows, it can be installed [here](https://msdn.microsoft.com/en-us/powershell/scripting/topic/installing-windows-powershell).

1. Install [Python](https://www.python.org/downloads/windows). The Lingotek Translation Utility is written for Python 2.7.6+ (may support both Python2 and Python3 in the future). 
  * Python 2.7.9+ version is suggested because it already includes `pip`
  * Download the MSI Installer for easy installation.
  * Run the installer
2.  Run `pip` by running `C:\Python27\Scripts\pip.exe`
  * `pip` can be run directly in the `C:\Python27\Scripts\` folder
  * In order to run `pip` without having to type out the full path, add `pip` to the Powershell environment path. 
  * `[Environment]::SetEnvironmentVariable("Path", "$env:Path;C:\Python27\Scripts", "User")`
  * Restart Powershell
3. Download the Lingotek Translation Utility by running `pip install ltk`. 
4. Run the Lingotek Translation Utility by using `ltk`.

* Optional: in order execute Python scripts, run C:\Python27\python.exe
  * Add Python to your PATH variable so python.exe can be executed easily in the future
  * `[Environment]::SetEnvironmentVariable("Path", "$env:Path;C:\Python27", "User")`
  * Note: `C:\Python27` should be replaced with the path to wherever Python is installed.
  * Restart Powershell for the changes to take effect

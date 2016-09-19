**Install on Windows manually**

1. Install [Python](https://www.python.org/downloads/windows). The Lingotek Translation Utility is written for Python 3.4.3+ 
  * Download the MSI Installer for easy installation.
  * Run the installer
2.  Run `pip` by running `C:\Python34\Scripts\pip.exe`
  * `pip` can be run directly in the `C:\Python34\Scripts\` folder
  * In order to run `pip` without having to type out the full path, add `pip` to the Powershell environment path. 
  * `[Environment]::SetEnvironmentVariable("Path", "$env:Path;C:\Python34\Scripts", "User")`
  * Restart Powershell
3. Download the Lingotek Translation Utility by running `pip install ltk`. 
4. Run the Lingotek Translation Utility by using `ltk`.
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


* Optional: in order execute Python scripts, run C:\Python34\python.exe
  * Add Python to your PATH variable so python.exe can be executed easily in the future
  * `[Environment]::SetEnvironmentVariable("Path", "$env:Path;C:\Python34", "User")`
  * Note: `C:\Python34` should be replaced with the path to wherever Python is installed.
  * Restart Powershell for the changes to take effect

**Debugging**  

***Permission denied error with watch***  
Example: PermissionError: [Errno 13] Permission denied: 'watch_dir/test.html'  

If your system has antivirus auto protect activated, then you may encounter permission errors with specific file types. Make sure that your watch directory is excluded from auto protect.
**Note**: These instructions are for Windows Powershell, which should be included in Windows 8+. If using older versions of Windows, it can be installed [here](https://msdn.microsoft.com/en-us/powershell/scripting/topic/installing-windows-powershell). 
We suggest installing on Windows using Miniconda. [Instructions are included](https://github.com/Lingotek/filesystem-connector/wiki/Installing-on-Windows-Manually) for those who would like to install on Windows manually.

**Install on Windows using Miniconda** : Miniconda provides an easy way to set up the environment for filesystem-connector. 

1. Install Miniconda

  Miniconda is an open source package management system and environment management system. It helps install the environment for you including python and pip for setting up and using the Filesystem Connector.
  
  Miniconda can be downloaded at http://conda.pydata.org/miniconda.html

2. Check the system.

  After you install Miniconda, you can check the version of python and pip to make sure it is installed on your system.

    ``` python -V ```

    ``` pip -V ```

3. Install the Filesystem Connector
  If everything is set up correctly, you can use pip to install Lingotek's Filesystem Connector.

    ``` pip install ltk ```

4. Run the Filesystem Connector

    ```
ltk  
Usage: ltk [OPTIONS] COMMAND [ARGS]...

Options:
  --version  Show the version and exit.
  -q         Will only show warnings
  -v         Show API calls. Use -vv for API responses.
  --help     Show this message and exit.

Commands:
  add       Adds content, could be one or multiple files specified by the Unix
            shell pattern
  clean     Cleans up the associations between local documents and documents
            in Lingotek
  config    view or change local configuration
  download  downloads translated content of document(s)
  import    import documents from Lingotek Cloud,...
  init      connects a local project to Lingotek
  list      shows docs, workflows, locales, or formats
  pull      pulls all translations for added documents
  push      Sends updated content to Lingotek for documents that have been
            added
  request   Add targets to document(s) to start translation; defaults to the
            entire project
  rm        Disassociate local doc(s) from Lingotek Cloud and deletes the
            remote copy
  status    Gets the status of a specific document or all documents
  watch     Watches local and remote files
```

* Optional: in order execute Python scripts, run C:\Python34\python.exe
  * Add Python to your PATH variable so python.exe can be executed easily in the future
  * `[Environment]::SetEnvironmentVariable("Path", "$env:Path;C:\Python34", "User")`
  * Note: `C:\Python34` should be replaced with the path to wherever Python is installed.
  * Restart Powershell for the changes to take effect

**Debugging**  

***Permission denied error with watch***  
Example: PermissionError: [Errno 13] Permission denied: 'watch_dir/test.html'  

If your system has antivirus auto protect activated, then you may encounter permission errors with specific file types. Make sure that your watch directory is excluded from auto protect.
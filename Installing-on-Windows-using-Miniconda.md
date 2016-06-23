1. Install Miniconda

  Miniconda is an open source package management system and environment management system. It helps you to install the environment for you including python and pip for setting up and using the filesystem connector.
  
  Miniconda can be downloaded at http://conda.pydata.org/miniconda.html

  (Miniconda with Python 3.5 is supported with the current version)

2. Check the system.

  After you install Miniconda, you can check the version of python and pip to make sure it is installed on your system.

    ``` python -V ```

    ``` pip -V ```

3. Install filesystem connector
  If everything is set up correctly, you can use pip to install Lingotek's filesystem connector.

    ``` pip install ltk ```

4. Run filesystem-connector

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
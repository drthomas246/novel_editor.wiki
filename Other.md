### Convert to executable
- The py2exe.bat file is a batch file for converting a py file into an executable file such as Windows.  
To use it, use pyinstaller. Enter the following code in the terminal editor and install it.

```
$ pip install pyinstaller
```

### About saved files
- Saved files are saved with a .ned extension.  
The .ned entity has only changed the extension of the zip file, so you can unzip it by converting it back to .zip. (However, some decompression software may be garbled.)  
When unzipped, the data folder contains the major character, occupation, space, event, and nobel folders. There is a small text folder in each folder, where the data is stored in text format.

### About coverage measurement
- Coveragepy is used to measure the coverage of Python code.  
To use, install Coveragepy.
```
$ pip install coverage
```
- Enter the following command to measure coverage.
```
$ coverage run ./source/novel_editor.py arg1 arg2
```
- After that, execute the following command to output a detailed coverage report in HTML to the htmlcov folder.
```
$ coverage html
```
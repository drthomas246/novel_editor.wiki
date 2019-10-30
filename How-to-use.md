- The development environment uses Windows 10 python Version 3.7.4 64bit version.
- I confirmed that it can also be started on Ubuntu 19.04.
- I think that it can be executed in other environments if the python version matches, but since it has not been confirmed, please do it at your own risk.
- It uses jaconv (character conversion) library, janome (morpheme analysis engine) library, pyttsx3 (speech synthesis) library, Wikipedia-API (wikipedia search) library, and Pillow(image processing) library.
- If you have not installed it, enter the following code in the terminal editor and install it.
```
$ pip install 'jaconv==0.2.4'
$ pip install 'Janome==0.3.9'
$ pip install 'pyttsx3==2.71'
$ pip install 'wikipedia-api==0.5.3'
$ pip install 'Pillow==6.2.1'
```
- There is a novel_editor.py file in the source folder. This is the executable file.
- Other than the above libraries, standard libraries are used, so if you install the above, you should be able to run it.
- The one compiled for Windows is in Releases (for 64bit). Double-click to start.  
Delete the novel_editor folder. The registry is not dirty.
- The save file save format has changed since ver0.2.0b. Opening a file so far will destroy the worst save file itself.  
If you use ver0.2.0b or later for the first time, please use it after converting the file save format with change.exe in Releases.  
Once changed, it can be saved without using change.exe.
Disclaimer: PythonQT and RTmidi are NOT neccecary to build run CsoundQT.

Assuming already installed csound version 6.04 or later. In this walktrough I seperate between sudo and user commands by $ (user) and # (super-user/root), never execute as root except indicated by # sign.<br>
### 1. Qt and Python<br>
It is recommended to build CsoundQt against Qt5 (best if Qt 5.3 or later), but it works also with qt4.

See if you have already qt5 or qt4 installed by typing in the command: ```$ qmake-qt5```  or ```$ qmake-qt4``` if the terminal returns ```bash: qmake-qt5: command not found...``` then install qt5/qt4 by ```# dnf install qt-creator.x86_64 qt5-qtbase-devel.x86_64```  or ```# dnf install qt-creator.x86_64 qt-devel.x86_64```

Make sure that you have Python 2.6 or (more likely) 2.7 installed and it's development package by typing ```# dnf install python-devel-2.7* ``` (either dnf package manager will prompt you that you have this already installed or will install it along with required python packages).

### 2. Download source files
1. The CsoundQT
Get the latest coundQt by downloading the master as zip
https://github.com/mantaraya36/CsoundQt/archive/master.zip
or (assuming git installed) open the terminal and go to any directory (this tutorial will use the home (~/) directory)
```$ git clone https://github.com/mantaraya36/CsoundQt.git```

2. PythonQT (PythonQt3.0.zip is the latest version as of this writing)
http://sourceforge.net/projects/pythonqt/files/

3. RTmidi
http://www.music.mcgill.ca/~gary/rtmidi/release/rtmidi-2.1.0.tar.gz

You can unpack these compressed files as wished, but for this tutorial I am going to unzip csoundqt to home directory ~/csoundqt-0.9.0-src and unzip pythonqt and rtmidi as subdirectories ~/csoundqt-0.9.0-src/PythonQt3.0 and ~/csoundqt-0.9.0-src/rtmidi-2.1.0

### 3. Compilation
First compile PythonQT. Open ~/csoundqt-0.9.0-src/PythonQt3.0/build and edit the textfile python.prf change unix:PYTHON_VERSION=2.6 into unix:PYTHON_VERSION=2.7 (or the number corresponding to your python version). Then go back one directory, fire up the terminal and compile it by ```$ qmake-qt5``` or  ```$ qmake-qt4``` and follow that by ```$ make all```. PythonQT libs need to be in your path. Either add them to your path in your .bash or .bash_profile file. But the quickest way would be to open ~/csoundqt-0.9.0-src/PythonQt3.0/lib in the terminal and execute as root: ```# cp libPythonQt* /usr/lib64/```

Then compile RTmidi. Go to ~/csoundqt-0.9.0-src/rtmidi-2.1.0 in your terminal and type ```$ ./configure``` followed by ```$ make```.

Lastly compile CsoundQT. Open in your text editor ~/csoundqt-0.9.0-src/PythonQt3.0/qcs.pro and make following adjustments.
replace:
<p># RTMIDI_DIR</p>
<p># PYTHONQT_SRC_DIR</p>
with:<br>
RTMIDI_DIR += ./rtmidi-2.1.0<br>
PYTHONQT_SRC_DIR += ./PythonQt3.0
<br>
and replace:
<p># CONFIG+=pythonqt  # To build with PythonQt support</p>
<p># CONFIG+=rtmidi   # To build with RtMidi support</p>
with:<br>
CONFIG+=rtmidi<br>
CONFIG+=pythonqt
<br>
Finally compile by running ```$ qmake-qt4 qcs.pro``` followed by ```$ make``` (if you get undefined reference error here then do ```$ make clean```, if error free, then continue). Then lastly ```$ make all``. If success, then executeable binary file should have appeared in ~/csoundqt-0.9.0-src/bin **CsoundQt-d-py-cs6** if not executeable by double clicking, then change permissions with chmod.

Enjoy fully featured CsoundQt!
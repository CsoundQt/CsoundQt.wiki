_The main building instructions are in https://github.com/CsoundQt/CsoundQt/blob/master/BUILDING.md, which should be up to date. Here we offer a step-by-step instruction for the OSX build as of february 2016 (OSX 10.10, Qt 5.5)._

See notes about building PythonQt on OSX 10.12 with Qt 5.7/5.8 below by PythonQt Chapter.

We describe here building with QtCreator, which is most easy. You can also use the commandline tools (see *build-deploy-csoundqt-osx.sh* script in *bin* directory of the source as an example).

#### Basic Version
*   Download and install the latest QtCreator from http://www.qt.io/download.
_NB! The suggested version is 5.4.2 (5.5 has bug for resizing floating docks and PythonQt does not support 5.6 yet. Direct link to offline installer is: <http://download.qt.io/archive/qt/5.4/5.4.2/qt-opensource-mac-x64-clang-5.4.2.dmg>
*   In QtCreator, choose New Project > Import Project > Git Clone. Insert https://github.com/CsoundQt/CsoundQt.git as Repository.
*   The correct project file is *qcs.pro*. If QtCreator opens qcs-haiku or something else, it is wrong. Click“Cancel”, then “Open project” and choose “qcs.pro” from the CsoundQt source directory. 
*   Install Csound from the latest OSX installer (see http://csound.github.io/download.html). If you use your own build, you will have to adjust the paths in qcs-macx.pro.
*   Open the Terminal and execute this line:  
  `sudo ln /usr/local/lib/libcsnd6.6.0.dylib /usr/local/lib/libcsnd6.dylib`  
*   In QtCreator, disable "Shadow Build" in Projects > Build Settings > General.
*   Select Build > Build Project. Choose "Release" for build type (the button above Run and Debug).
*   It makes sense to use as many cores as you can to build quicker.Add a key -j<number of threads> to Projects -> Build steps -> Make -> Details -> Make arguments. (Like  ‘-j8’).
*   You should now be able to build a basic version of CsoundQt which can be executed after building.

#### With RtMidi
*   Download the latest version of RtMidi at http://www.music.mcgill.ca/~gary/rtmidi in the same folder as your CsoundQt sources folder is.
*   Now uncomment the line  
  `CONFIG+=rtmidi`  
in qcs.pro and build again. You should now get a working version of CsoundQt with RtMidi support (to check, go to Configure > Realtime MIDI, and see if you can select one of the input devices you have connected).

_NB!  If you build with different settings, always do Rebuild or `make clean` before!_

#### With PythonQt

Note: currently the newest version is PythonQt 3.1. It is possible to build also with Qt 5-7 or 5.8 but it needs some tweaking:
- insert #include < Python.h> BEFORE other #include lines in following files:  PythonQtClassInfo.cpp,
PythonQtMethodInfo.cpp. See <https://sourceforge.net/p/pythonqt/discussion/631393/thread/d224d37d/> for discussion

- comment out two last declarations in com_trolltech_qt_core_builtin0.h, line 1275:
/* WindowOkButtonHint = Qt::WindowOkButtonHint,   WindowCancelButtonHint = Qt::WindowCancelButtonHint */

then you should be able to build

*  Download the latest version of PythonQt from https://sourceforge.net/projects/pythonqt/files/pythonqt and unpack it to the same folder where already your CsoundQt and RtMidi source folders are.
*  Edit the file build/python.prf in the PythonQt source directory (in QtCreator project tree src->python->python.prf). Change it to the python version you have, for instance:  
   `unix:PYTHON_VERSION=2.7`
*  Disable shadow build in QtCreator -> Projects. Choose “Release” as build kit.
*  Build the PythonQt.pro
*  Copy all dylibs from the lib folder in your PythonQt build directory to /usr/local/lib, for instance:  
  `cd ~/src/PythonQt3.0/lib`  
  `sudo cp libPythonQt* /usr/local/lib/`   
*  Now uncomment the line  
  `CONFIG+=pythonqt`  
in qcs.pro and build again. You should now get a working version of CsoundQt with PythonQt support (to check, see if the Python Scratchpad is there when you launch CsoundQt).
*  If the CsoundQt menu is without the Scripts item, set the Python Script directory in Configure > Environment to the src/Scripts dir of your CsoundQt sources. Close CsoundQt, and once you relaunch CsoundQt the Python scripts should be there.


### RECORD SUPPORT

* Uncomment *CONFIG+=record_support* in *qcs.pro*
* Rebuild.
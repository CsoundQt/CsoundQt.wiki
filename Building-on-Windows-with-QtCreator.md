Tested on Windows 7 Professional, Qt 5.5.1 with mingw32, Csound 6.06-32bit

##Preparation

* install **Qt development kit** from http://www.qt.io/download-open-source/

_NB! Currently the newest version, Qt 5.6 breaks building PythonQt. If you want to use that, it is advised to use version 5.5.1. The installers are found here: http://download.qt.io/official_releases/qt/5.5/5.5.1/_ 

_NB! If you want to build with html5 support, you need to use qt wiht Microsoft Visual Studio Copiler (msvc), otherwise mingw32 will do as well. In the first case install allso MSVS community version, Qt supports 2012 and 2013 builds: https://www.visualstudio.com/  
Here the Qt version with mingw was used._ 

* Install **git** https://git-scm.com/download/win Basic info about using git: https://git-scm.com/doc

* Open QtCreator and **configure git**: Tools->Options-> Version Control -> Git.  
    - Depending how you installed git, you might need to enter the path of git, for example
    
    _Prepend to PATH: C:\Program Files\Git\bin_

    - Enter the command for finding git.exe in "Reopsotory Browser" box, for example 

    _Command: C:\Program Files\Git\bin\git.exe_

* **Clone CsoundQt** from Github:

    - Click on **New project**

    - Select **Import Project -> Git Clone**. Enter Repository https://github.com/CsoundQt/CsoundQt.git ,  
select  a dirctory in your computer where  the sources get copied to, press **Next** to start the process.

_NB! CsoundQt repository has two main branches - master (the state of last stable release) and develop, 
where you find the most recent fixes and enhancments. Since you build yourself, it makes definitely more sense to use the develop branch. This is the default branch in Github, so this gets activated automatically and you don't need to worry about anything else. See more about using the branches: https://github.com/CsoundQt/CsoundQt/wiki/Checking-out-develop-branch_

##Building basic version

* Open the **CsoundQt project** (file _qcs.pro_ in root folder of sources)

_NB! There are many project files (with .pro ending) in CsoundQt source folder. The main project file that you should open is **qcs.pro**. If QtCreator opens automatically something else (like qcs-win32.pro) while importing the git repository, close it and open qcs.pro._

* Choose "Release" for the project type (the button above "Run" on the left toolbar of QtCreator window)

* If you have multicore processor (like most computers nowadays do), it fastenes the building process considerably if you set _make_ to use multiple cores: click on **Projects-> Build steps-> Details**, add _-j8_ (or how many CPU threads you want to use) to box **Make arguments**.

* For basic version just press **Build**. Might be that you need to change something in file _qcs-win32.pro_ or add file _config.user.pri_ setting custom directories of Csound or other components are not found. See qcs.pro for details. If Csound is installed in usual way, it should work out of the box.

* If build ends without errors, press **Run** to start your CsoundQt.

## Building with RTMIDI

* It is recommended to build CsoundQt with RTMIDI support - it enables to use CsoundQt internal MIDI module that is more stable, forwards MIDI to Csound and takes care of Midi Learn and associating widgets with MIDI controllers

* dowload sources from https://www.music.mcgill.ca/~gary/rtmidi/index.html#download and unpack to CsoundQt source folder or next to it (then it will be found automatically).

* uncomment the line  ´CONFIG+=rtmidi´  in _qcs.pro_ and rebuild (Build->Rebuild). You should now get a working version of CsoundQt with RtMidi support (to check, go to Configure > Realtime MIDI, and see if you can select one of the input devices you have connected).

## Building with PytohnQt

First you need to build PythonQt. Unfortunately this is troublesome on Windows. You need to make many "hacks" to get it build. Some good instructions are here:
https://sourceforge.net/p/pythonqt/discussion/631393/thread/bc622f3c/

In short:

* download Python version 2.7.9  https://www.python.org/ftp/python/2.7.9/python-2.7.9.msi
_NB! versions above 2.7.9 (Like 2.7.10, 2.7.11) don't work_

*  Add to PATH in System Enivronment variables

    C:\Qt\5.5\mingw492_32\bin;C:\Qt\Tools\mingw492_32\bin


> * PROBABLY NOT NECESSARY, as libpython.a is in C:\Python27\libs 
From Michael Gogin's documentationhttps://github.com/csound/csound/blob/develop/How_to_Build_Csound_and_CsoundQt_on_Windows.doc
> Create a MinGW import library for Python in the Python libs directory by running:
>    
>    ´gendef c:/Windows/system32/python27.dll´
>
>    ´dlltool --input-def python27.def --dllname python27 --output-lib libpython27.a´
>
> Please note, this must be done every time the version of Python or the version of the MinGW compiler changes.

* Download the latest version of PythonQt from https://sourceforge.net/projects/pythonqt/files/pythonqt and unpack it to the same folder where already your CsoundQt and RtMidi source folders are.

* Make following changes in various source files:

    - Edit the file _build/python.prf_ in the PythonQt source directory (in QtCreator project tree src->python->python.prf). Change it to the python version you have, for instance:

    `win32:PYTHON_VERSION=27`

    - If you build wiht mingw32, you need to change one line in src->src.pri:
comment  line win32:QMAKE_CXXFLAGS += /bigobj -  this is oa MSVC specific option:

    `#win32:QMAKE_CXXFLAGS += /bigobj`

As stated in python.prf:
>  # Make sure that you set the environment variable PYTHON_LIB to point to the directory where the python libs are located. When using the prebuild Python installer, this will be:   
>    set PYTHON_PATH = c:\Python27
>
>    set PYTHON_LIB  = c:\Python27\libs
>
>you need to set these environment variables 

or just hardcode in in the _python.prf_ file:

    win32:INCLUDEPATH += C:/Python27/include 
    win32:LIBS += C:/Python27/libs/python$${PYTHON_VERSION}$${DEBUG_EXT}.lib 

* Ma changes in following files:
1) python.prf:

    win32:LIBS +=$$(PYTHON_LIB)/libpython$${PYTHON_VERSION}$${DEBUG_EXT}.a

OR hardcode python path:

    win32:LIBS += C:/Python27/libs/libpython$${PYTHON_VERSION}$${DEBUG_EXT}.a

2) PythonQt.prf:

    win32::LIBS += $$PWD/../lib/libPythonQt$${DEBUG_EXT}.a

CHANGE (extention from .lib to .dll):

    win32::LIBS += $$PWD/../lib/PythonQt$${DEBUG_EXT}.dll #was: .lib

4) PythonQt_QtAll.prf:

    win32::LIBS += $$PWD/../lib/libPythonQt_QtAll$${DEBUG_EXT}.a

CHANGE: (extention from .lib to .dll)

    win32::LIBS += $$PWD/../lib/PythonQt_QtAll$${DEBUG_EXT}.dll #was: .lib


* Disable shadow build in QtCreator **Projects->General**

* Choose Release for build type (if you want to build CsoundQt in debug mode for debugging, use Debug mode also here).

* Build the PythonQt.pro project in QtCreator.

    - building with msys2/mingw62 Qt 5.6.1 PythonQt 3.1 needed to comment out lines  
//using ::hypot;
//using ::hypotf;
//using ::hypotl;
in cmath.h see <https://sourceforge.net/p/pythonqt/discussion/631392/thread/188d4e7c/>  


* If it succeeds, configure CsoundQt to find PythonQT.

    - change in qcs-win32.pro:

    `DEFAULT_PYTHONQT_SRC_DIRS = "C:\Users\Kasutaja\Documents\src\PythonQt3.0"`

Or set this line in file _config.user.pri_ (that you may need to create)

OR copy (and rename) PythonQt3.0 to _c:\PythonQt_

* Uncomment in qcs.pro

   `CONFIG+=pythonqt   # To build with PythonQt support`

* and rebuild.

* Copy _PythonQt.dll_ and _PythonQt_QtAll.dll_ from folder _PythonQt3.0/lib_ the bin foldrer where your CsoundQT executable (CsoundQt-d-py-cs6) is built. 

* Run CsoundQt and see if python console is there.

* Add _Scripts_ folder in **Configure->Environment->Python script dir** to _src/Scripts_ in you CsoundQt source dir.

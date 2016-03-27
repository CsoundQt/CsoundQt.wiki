This is draft... - first notes

Tested on Windows 7 Professional, Qt 5.5.1 with mingw32 (32 bit build)

* install Qt development kit from http://www.qt.io/download-open-source/
> - if you want to build with html5 support, you need to use qt wiht msvs copiler, otherwise mingw32 will do as well. You can choose between either online installer (whre you can choose between components) or offline installer. The latter might be easier since you don't need to choose between the different links. Direct link to latest Qt (Qt 5.6) for 64bit system with MS Visual Studio compiler: 
http://download.qt.io/official_releases/qt/5.6/5.6.0/qt-opensource-windows-x86-msvc2013_64-5.6.0.exe

* Install git https://git-scm.com/download/win basic info about using git: https://git-scm.com/doc

* Open QtCreator and configure git: Tools->Options-> Version Control -> Git. 
- Depending how you installed git, you might need to enter the path of git, for example
Prepend to PATH: C:\Program Files\Git\bin
- Enter the command for finding git.exe in "Reopsotory Browser" box, for example 
Command: C:\Program Files\Git\bin\git.exe

* Clone and open CsoundQt from Github:
- Create new project
- Select "Import Project" -> Git Clone. Enter Repository https://github.com/CsoundQt/CsoundQt.git ,  
select  a dirctory in your computer where  the sources get copied to, press Next to start the process.
NB! CsoundQt repository has two main branches - master (the state of last stable release) and develop, 
where you find the most recent fixes and enhancments. Since you build yourself, it makes definitely more sense to use the develop branch. This is the default branch in Github, so this gets activated automatically and you don't need to worry about anything else. See more about using the branches: https://github.com/CsoundQt/CsoundQt/wiki/Checking-out-develop-branch
- _NB! There are many project files (with .pro ending) in CsoundQt source folder. The main project file that you should open is **qcs.pro**. If QtCreator opens automatically something else (like qcs-win32.pro), close it and open qcs.pro._

* Choose "Release" for the project type (the button above "Run" on the left toolbar of QtCreator window)
* Try to build a basic version - just press "Build". Might be that you need to change something in qcs-win32.pro or add a config.user.pri if some directories for CSound or else are not found.

* If everything works fine, try build with RTMIDI support
- dowload sources from https://www.music.mcgill.ca/~gary/rtmidi/index.html#download and unpack to CsoundQt source folder or next to it (then it will be found automatically).
* uncomment the line  ´CONFIG+=rtmidi´  in qcs.pro and rebuild (Build->Rebuild). You should now get a working version of CsoundQt with RtMidi support (to check, go to Configure > Realtime MIDI, and see if you can select one of the input devices you have connected).

WITH PYTHONQT

See alsos notes from: https://github.com/csound/csound/blob/develop/How_to_Build_Csound_and_CsoundQt_on_Windows.doc

See also:
https://sourceforge.net/p/pythonqt/discussion/631393/thread/bc622f3c/

Preparation: download python 2.7, version may not be older than 2.7.9:
 https://www.python.org/ftp/python/2.7.9/python-2.7.9.msi

 
From Michaels' document:

Set mingw etc to be in path.

Create a MinGW import library for Python in the Python libs directory by running:

    gendef c:/Windows/system32/python27.dll
    dlltool --input-def python27.def --dllname python27 --output-lib libpython27.a
Please note, this must be done every time the version of Python or the version of the MinGW compiler changes.


 Download the latest version of PythonQt from https://sourceforge.net/projects/pythonqt/files/pythonqt and unpack it to the same folder where already your CsoundQt and RtMidi source folders are.


Edit the file build/python.prf in the PythonQt source directory (in QtCreator project tree src->python->python.prf). Change it to the python version you have, for instance:
win32:PYTHON_VERSION=27
Disable shadow build (Projects->General)
Choose Release for build type (if you want to build CsoundQt in debug mode for debuggind, use Debug mode also here).
Build the PythonQt.pro project in QtCreator.

If you build wiht mingw32, you need to change one line in src->src.pri:
comment  line win32:QMAKE_CXXFLAGS += /bigobj -  this is oa MSVC specific option:
    #win32:QMAKE_CXXFLAGS += /bigobj

As stated in python.prf:
  # Make sure that you set the environment variable PYTHON_LIB to point to
  # the directory where the python libs are located.
  #
  # When using the prebuild Python installer, this will be:
  # set PYTHON_PATH = c:\Python27
  # set PYTHON_LIB  = c:\Python27\libs

or just hardcode in in the python.prf file:
    win32:INCLUDEPATH += C:/Python27/include #<-hardcoded: $$(PYTHON_PATH)/PC $$(PYTHON_PATH)/include
    win32:LIBS += C:/Python27/libs/python$${PYTHON_VERSION}$${DEBUG_EXT}.lib 

Create a MinGW import library for Python in the Python libs directory by running:

gendef c:/Windows/system32/python27.dll
dlltool --input-def python27.def --dllname python27 --output-lib libpython27.a

Got an error:

g++ -c -pipe -fno-keep-inline-dllexport /bigobj -O2 -frtti -Wall -Wextra -fexceptions -mthreads -DUNICODE -DPYTHONQT_EXPORTS -DQT_NO_DEBUG -DQT_WIDGETS_LIB -DQT_GUI_LIB -DQT_CORE_LIB -I..\..\PythonQt3.0\src -I. -I..\..\PythonQt3.0\src -I/PC -I/include -I..\..\PythonQt3.0\src -IC:\Qt\5.5\mingw492_32\include -IC:\Qt\5.5\mingw492_32\include\QtWidgets -IC:\Qt\5.5\mingw492_32\include\QtGui -IC:\Qt\5.5\mingw492_32\include\QtANGLE -IC:\Qt\5.5\mingw492_32\include\QtCore -Irelease -IC:\Qt\5.5\mingw492_32\mkspecs\win32-g++  -o release\PythonQtStdDecorators.o ..\..\PythonQt3.0\src\PythonQtStdDecorators.cpp
g++: error: /bigobj: No such file or directory 
/bigobj is flag for msvc - try with qt with msvc compiler
Download and install Microsoft Visual Studio community version https://www.visualstudio.com/en-us/products/visual-studio-community-vs.aspx
or Visual Studio Express https://www.microsoft.com/en-us/download/details.aspx?id=34673

Ran Qt Maintenance tool Add or Remove components -> QT -> checked msvc2012-32bit (NB! for msvc2013 QtCreator did not find appropriate compiler)

 


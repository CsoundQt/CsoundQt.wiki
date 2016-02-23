_The main building instructions are in https://github.com/CsoundQt/CsoundQt/blob/master/BUILDING.md, which should be up to date. Here we offer a step-by-step instruction for the Debian build as of february 2016 (Debian 8.1, Qt 5.5)._

We describe here building with QtCreator, which is most easy. You can also use the commandline tools (see the nightly_build.py script as an example).

#### Basic Version
*   Download and install the latest QtCreator from http://www.qt.io/download.
*   In QtCreator, choose New Project > Import Project > Git Clone. Insert https://github.com/CsoundQt/CsoundQt.git as Repository.
*   Csound must be installed. I use a Csound build according to https://github.com/csound/csound/blob/develop/BUILD.md.
*   In QtCreator, disable "Shadow Build" in Projects > Build Settings > General and set up the settings to your environment. Choose "Release" instead of "Debug" unless you want to develop CsoundQt.
*   Select Build > Build Project. You should now build a basic version of CsoundQt which can be executed after building.

#### With RtMidi
*   Download the latest version of RtMidi at http://www.music.mcgill.ca/~gary/rtmidi in the same folder as your CsoundQt sources folder is.
*   According to your version of RtMidi you might need to add your version number to the relevant line in "config.pri" , for instance:  
  `DEFAULT_RTMIDI_DIRNAME="rtmidi-2.1.1"`
*   Now uncomment the line  
  `CONFIG+=rtmidi`  
in qcs.pro and build again. You should now get a working version of CsoundQt with RtMidi support (to check, go to Configure > Realtime MIDI, and see if you can select one of the input devices you have connected).

#### With PythonQt
*  Download the latest version of PythonQt from https://sourceforge.net/projects/pythonqt/files/pythonqt and unpack it to the same folder where already your CsoundQt and RtMidi source folders are.
*  Edit the file build/python.prf in the PythonQt source directory (in QtCreator project tree src->python->python.prf). Change it to the python version you have, for instance:  
   `unix:PYTHON_VERSION=2.7`
*  Again, disable Shadow Build and adjust the variables to your configuration.
*  Build the PythonQt.pro project in QtCreator. 
*  Add these libs to your PATH, for instance:   
   `cd /etc/ld.so.conf.d/`  
   `sudo nano libc.conf`  
   Add here your path to the libs, for instance /home/jh/src/PythonQt3.0/lib, then run  
   `sudo ldconfig`  
*  Now uncomment the line  
  `CONFIG+=pythonqt`  
in qcs.pro and build CsoundQt. You should now get a working version of CsoundQt with PythonQt support called CsoundQt-d-py-cs6 (to check, see if the Python Scratchpad is there when you launch CsoundQt).
*  You may have to set the Python Script directory in Configure > Environment to the src/Scripts dir of your CsoundQt sources. 
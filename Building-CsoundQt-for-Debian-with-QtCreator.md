_The main building instructions are in https://github.com/CsoundQt/CsoundQt/blob/master/BUILDING.md, which should be up to date. Here we offer a step-by-step instruction for the Debian build as of february 2016 (Debian 8.1, Qt 5.5), with some additions on building on Xubuntu on july 2018 (Qt 5.10)._

We describe here building with QtCreator, which is most easy. You can also use the commandline tools (see the nightly_build.py script as an example).

#### Basic Version
*   Csound must be installed. I use a Csound build according to https://github.com/csound/csound/blob/develop/BUILD.md.
*   Download and install the latest QtCreator from http://www.qt.io/download. Choose properties by rt-clicking on the file and choose "executable".
*   In QtCreator, choose New Project > Import Project > Git Clone. Insert https://github.com/CsoundQt/CsoundQt.git as Repository.
*   In QtCreator, disable "Shadow Build" in Projects > Build Settings > General and set up the settings to your environment. Choose "Release" instead of "Debug" unless you want to develop CsoundQt.
*   If the Project is displayed as a .haiku-project, close the project and choose among the list of files displayed at the "open project" -dialog the .qcs.project file to open.
*   Select Build > Build Project. You should now build a basic version of CsoundQt which can be executed after building. If you should experience error-messages about missing components of the system do not despair but install them and relaunch your Qt-creator-Project again to build CsoundQt.

**Problems:**  
1st error message: "cannot find -lGL"

solution: sudo apt-get install mesa-common-dev

2nd error message: "libGL.so not found" 

solution: I found following files in a directory named "mesa" at my computer:  
/usr/lib/x86_64-linux-gnu/mesa/libGL.so.1  
/usr/lib/x86_64-linux-gnu/mesa/libGL.so.1.2.0  

I installed "libGL.so" into the same directory. Perhaps it is necessary to use the command
   `sudo ln /usr/lib/x86_64-linux-gnu/mesa/libGL.so.1.2.0  /usr/lib/x86_64-linux-gnu/mesa/libGL.so` 
to create libGL.so as link to libGL.so.1.2.0.
Now its content is listed like this:  

/usr/lib/x86_64-linux-gnu/mesa/libGL.so  
/usr/lib/x86_64-linux-gnu/mesa/libGL.so.1  
/usr/lib/x86_64-linux-gnu/mesa/libGL.so.1.2.0  


Building of  CsoundQt  is finished if you see a green bar.
If CsoundQt now executes, make a last step, the final Installation into your system: Cd in Terminal to the „bin“ folder, in which CsoundQt has been built. There should be a makefile-document in this folder.  Type in Terminal the command `sudo make install` and hit "Return". Done!



#### With RtMidi
*   Download the latest version of RtMidi at http://www.music.mcgill.ca/~gary/rtmidi in the same folder as your CsoundQt sources folder is.
*   According to your version of RtMidi you might need to add your version number to the relevant line in "config.pri" , for instance:  
  `DEFAULT_RTMIDI_DIRNAME="rtmidi-3.0.0"`
*   Now add the build step (Projects > Build Steps > Additional arguments) 
  `CONFIG+=rtmidi`  
(or uncommend the line in qcs.pro) and rebuild. You should now get a working version of CsoundQt with RtMidi support (to check, go to Configure > Realtime MIDI, and see if you can select one of the input devices you have connected).

#### With PythonQt
*  Download the latest version of PythonQt from https://sourceforge.net/projects/pythonqt/files/pythonqt and unpack it to the same folder where already your CsoundQt and RtMidi source folders are.
*  Edit the file build/python.prf in the PythonQt source directory (in QtCreator project tree src->python->python.prf). Change it to the python version you have, for instance:  
   `unix:PYTHON_VERSION=2.7` NOTE: This is obviously no longer necessary for PythonQt 3.2.
*  Again, disable Shadow Build and adjust the variables to your configuration.
*  Build the PythonQt.pro project in QtCreator. 
*  Add these libs to your PATH, for instance:   
   `cd /etc/ld.so.conf.d/`  
   `sudo nano libc.conf`  
   Add here your path to the libs, for instance /home/jh/src/PythonQt3.0/lib, then run  
   `sudo ldconfig`  
*  Now add the build step
  `CONFIG+=pythonqt`  
(or uncomment this line in qcs.pro) and build CsoundQt. You may have to add in qcs-unix > qcs-unix.pro your PythonQt version as PYTHONQT_VARIANTS (e.g. "PythonQt3.2").
You should now get a working version of CsoundQt with PythonQt support called CsoundQt-d-py-cs6 (to check, see if the Python Scratchpad is there when you launch CsoundQt).
*  You may have to set the Python Script directory in Configure > Environment to the src/Scripts dir of your CsoundQt sources. 
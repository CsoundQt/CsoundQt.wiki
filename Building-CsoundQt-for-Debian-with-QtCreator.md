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

2nd error message: "libGL.so not found" or "-lGL not found"

solution: I found following files in a directory named "mesa" at my computer:  
/usr/lib/x86_64-linux-gnu/mesa/libGL.so.1  
/usr/lib/x86_64-linux-gnu/mesa/libGL.so.1.2.0  

I installed "libGL.so" into the same directory. Perhaps it is necessary to use the command
   `sudo ln -s /usr/lib/x86_64-linux-gnu/mesa/libGL.so.1.2.0  /usr/lib/x86_64-linux-gnu/mesa/libGL.so` 
to create libGL.so as link to libGL.so.1.2.0.
Now its content is listed like this:  

/usr/lib/x86_64-linux-gnu/mesa/libGL.so  
/usr/lib/x86_64-linux-gnu/mesa/libGL.so.1  
/usr/lib/x86_64-linux-gnu/mesa/libGL.so.1.2.0  

If the linking error persists, create a link in the /usr/lib/x86_64-linux-gnu directory:
   `sudo ln -s /usr/lib/x86_64-linux-gnu/mesa/libGL.so.1.2.0  /usr/lib/x86_64-linux-gnu/libGL.so` 

Building of  CsoundQt  is finished if you see a green bar.
If CsoundQt now executes, make a last step, the final Installation into your system: Cd in Terminal to the „bin“ folder, in which CsoundQt has been built. There should be a makefile-document in this folder.  Type in Terminal the command `sudo make install` and hit "Return". Done!



#### With RtMidi
*   Download the latest version of RtMidi at http://www.music.mcgill.ca/~gary/rtmidi in the same folder as your CsoundQt sources folder is.
*   According to your version of RtMidi you might need to add your version number to the relevant line in qcs(develop) > qcs-unix > config > config.pri , for instance:  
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

#### With HTML5 support
*   Add the build step
  `CONFIG+=html_webengine`  
to Projects > Build Settings > Build Steps > Additional arguments. Then choose Build > Rebuild project "qcs".
In CsoundQt's "bin" folder, you should now find a shared library called "CsoundQt-...-html-cs6".

#### Starting CsoundQt and basic settings
*   Open a Terminal. Type the path to the CsoundQt shared library, for instance
  `/home/me/src/CsoundQt-d-py-html-cs6-debug`
and press the Return key. CsoundQt should now launch.
*   To get the current Csound Manual, go to https://github.com/csound/csound/releases, download the manual_html.zip, unpack it and put it anywhere on your computer. In CsoundQt's Configuration > Environment, klick on the "..." button in the "Html Doc Directory" line. Select the Csound Manual on your computer, close the panel and restart CsoundQt. You should now see the Manual integrated in CsoundQT if you choose Help > Csound Manual.
*   Go to Configure > Run. Klick on "Buffer Size (-b)" and set the value to 256. Then klick on "HW Buffer Size (-B) and set the value to 1024. In the field "File (offline render)" check "Use CsoundQt options" and "Ask for Filename every time".

#### Using Jack
On Linux, Jack (www.jackaudio.org) is the preferred audio kit, in particular for multi channel usage. Jack is already installed when you install Csound via the command "apt-get build-dep csound". Here we describe how to install QJackCtl and how to set CsoundQt to work with Jack.
*   Open a terminal and type
  `sudo apt-get install qjackctl`
After pressing Return, the QJackCtl GUI will be installed and can be started via your Application menu.
Click on "Setup" and type "internal" instead of "(default)" for the Preset Name. Set "Frames/Period" to 512.
Then click on "Start". If you get an error message, try to follow the instructions. 
*   After having started Jack, launch CsoundQt and go to Configure > Run. Choose Jack as "RT Audio Module". Then type "adc:system:capture_" (instead of "adc") in the field for Input device (-i), and "dac:system:playback_" (instead of "dac") in the field for Output device (-o). Click "OK" and run any .csd file: Jack should now handle your audio.
*   For any new soundcard, just go to the QJackCtl setup, add a new name and select (under "Advanced") the output and input device. The CsoundQt settings do not change at all.
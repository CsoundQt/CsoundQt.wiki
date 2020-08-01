1. Install dependencies: `sudo apt-get install libxkbcommon-x11-0 mesa-common-dev librtmidi-dev`

2. Get CsoundQt sources:  
*    `cd ~`  
*    `mkdir src`  
*    `cd src`
*    `git clone https://github.com/CsoundQt/CsoundQt.git csoundqt` 

3. Get QtCreator:
*    Go to https://www.qt.io/download-open-source and click on the Download button. Save the qt-unified-linux-x64-3.2.3-online.run anywhere.
*    `cd` to this directory 
*    `chmod u+x qt-unified-linux-x64-3.2.3-online.run` to make the installer executable.
*    `./qt-unified-linux-x64-3.2.3-online.run`. Follow the installer. Select a Qt version on the "Select Components" page. 

4. Build CsoundQt with RtMidi and HTML5 support
*    Launch QtCreator.  
*    Open the file "qcs.pro" in the csoundqt folder.  
*    Disable "Shadow Build" in Projects > Build Settings > General and set up the settings to your environment.  
*    Choose "Release" instead of "Debug" unless you want to develop CsoundQt.  
*    Add the qmake arguments (Projects > Build Steps > qmake > Additional arguments) `CONFIG+=rtmidi CONFIG+=html_webengine`.  
*    Select Build > Build Project. It will appear in csoundqt/bin as *CsoundQt-d-html-cs6* and can be executed in the Terminal.

5. Add a Launcher
*    Open the CsoundQt .desktop file in the csoundqt directory.  
*    Add the path to your executable in the `Exec=` line, for instance  
     `Exec=/home/me/src/csoundqt/bin/CsoundQt-d-html-cs6` 
*    To add it to the Applications menu, run  
     `sudo cp csoundqt.desktop /usr/share/applications`

6. Add PythonQt support (with Python3)
*    `git clone https://github.com/MeVisLab/pythonqt.git`
*    Change line 8 in pythonqt/build/python.prf to the Python version of your system, e.g.
     `unix:PYTHON_VERSION=3.8`
*    Open the PythonQt.pro project in QtCreator.
*    Again, disable Shadow Build and adjust the variables to your configuration. (Build as release, not debug.)
*    Build the PythonQt.pro project (Ctrl+B).
*    `cd /etc/ld.so.conf.d/` 
*    `sudo nano libc.conf`
*    Add the path to the PythonQt libs, e.g.  
     `/home/me/src/pythonqt/lib/`  
     at the end of this file.
*    `sudo ldconfig`  
*    Go back to CsoundQt (qcs.pro) and add the argument `PYTHONQT_SRC_DIR=...`  
     (for instance= `PYTHONQT_SRC_DIR=/home/me/src/pythonqt`)  
     to the qmake Build Step.
*    Add the argument `CONFIG+=pythonqt` to the qmake Build Step.
*    Rebuild CsoundQt.
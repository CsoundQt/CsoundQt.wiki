0. `sudo apt-get install libxkbcommon-x11-0 mesa-common-dev librtmidi-dev`

1. `git clone https://github.com/CsoundQt/CsoundQt.git csoundqt` 

2. Go to https://www.qt.io/download-open-source and click on the Download button. Save the qt-unified-linux-x64-3.2.3-online.run anywhere.

3. `cd` to this directory 

4. `chmod u+x qt-unified-linux-x64-3.2.3-online.run` to make the installer executable.

5. `./qt-unified-linux-x64-3.2.3-online.run`. Follow the installer. Select a Qt version on the "Select Components" page. 

6. Launch QtCreator.  
   Open the file "qcs.pro" in the csoundqt folder.  
   Disable "Shadow Build" in Projects > Build Settings > General and set up the settings to your environment.  
   Choose "Release" instead of "Debug" unless you want to develop CsoundQt.  
   Add the build step (Projects > Build Steps > Additional arguments) `CONFIG+=rtmidi`.
   Select Build > Build Project. It will appear in csoundqt/bin as *CsoundQt-d-cs6* and can be executed in the Terminal.
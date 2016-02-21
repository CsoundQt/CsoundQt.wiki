-- this is just a temporary place; should be included later into a central place --

The paths in qcs-macx.pro are set up for using Csound from the OSX installer.

If you use Csound from the OSX installer, you may have to add a link like this:
  sudo ln libcsnd6.6.0.dylib libcsnd6.dylib

If you use the RTMidi for the OSX system, you might need to change the line in "config.pri" according to your version of RTMidi, for instance:
  DEFAULT_RTMIDI_DIRNAME="rtmidi-2.1.1"

PythonQt: Change src>python>python.prf to the version you have, for instance:
  unix:PYTHON_VERSION=2.7

In QtCreator, disable "Shadow Build" in Projects > Build Settings > General.

Copy all dylibs from the lib folder in your build directory, for instance:
  cd /Users/fmsbw/src/PythonQt3.0/lib
  sudo cp libPythonQt* /usr/local/lib/

If the menu is without the Scripts item, set the Python Script directory in Configure > Environment to the src/Scripts dir of your CsoundQt sources. Close CsoundQt, and hopefully the Python scripts will appear the next time you lauch CsoundQt.
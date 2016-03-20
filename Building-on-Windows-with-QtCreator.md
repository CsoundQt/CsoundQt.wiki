This is draft... - first notes

Tested on Windows 7 Professional, Qt 5.5.1 with mingw32 (32 bit build)

* install Qt development kit from http://www.qt.io/download-open-source/
- if you want to build with html5 support, you need to use qt wiht msvs copiler, otherwise mingw32 will do as well. You can choose between either online installer (whre you can choose between components) or offline installer. The latter might be easier since you don't need to choose between the different links. Direct link to latest Qt (Qt 5.6) for 64bit system with MS Visual Studio compiler: 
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
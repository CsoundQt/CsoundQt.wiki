## Before Start...
1. Please make sure that the Jack-driver for Csound is installed. This will be likely the case, if Jack was installed prior to the installation of  Csound.
2. You may verify the presence of Csound's Jack-support by checking, if the jack-plugin in the plugins-folder is present. It should be at /usr/local/lib/csound/plugins64-6.0/.
3. Another sign for Jack support is that Jack is available in the Configure>Run>Realtime Audio Module drop-down menue for the driver in CsoundQt.
4. If Jack support in Csound is missing, a fresh install/clone will help.

## Jack Settings
1. Something like this in the general Jack setup:  
![](images/Jack_setup_1.png)  
2. Select your audio device in "Advanced":  
![](images/Jack_setup_2.png)  

## CsoundQt Settings
1. Select Jack in CsoundQt configuration Run:  
![](images/Jack_CsoundQt_configuration.png)  
2. Make sure you have -B set to the same size as Jack.  
Here, Jack has 256 sample frames times 4 periods for one buffer, so 1024 samples:  
![](images/Jack_CsoundQt_configuration2.png)  

## Csound Header Block Settings
1. Please make sure that ksmps is set to a value that is equivalent to a power of 2. E.g. values of 16 or 32 will work, 10 won't.
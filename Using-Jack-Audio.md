## Before Start...

1. Please make sure that the Jack-driver for Csound is installed. This will be likely the case, if Jack was installed prior to the installation of  Csound.
2. In linux you may verify the presence of Csound's Jack-support by checking if the jack-plugin named "librtjack.so" in the plugins-folder is present. It should be at /usr/local/lib/csound/plugins64-6.0/.
3. Another sign for Jack support is that Jack is available in the Configure>Run>Realtime Audio Module drop-down menu for the driver in CsoundQt.
4. If Jack support in Csound is missing, a fresh install/clone of Csound will help, given that Jack 1 or Jack 2 is already present.
5. If you build Csound from source, the cmake variable `USE_JACK` should be set to on: `cmake -DUSE_JACK=ON ..` (it is ON by default)

## Jack Settings

A comprehensive wiki on Jack can be found here: https://github.com/jackaudio/jackaudio.github.com/wiki

A convenient way to interact with Jack is to install JackCtl. Some people warmly recommend to use Cadence instead, which is available here: https://kx.studio/Applications:Cadence

This is an example using JackCtl:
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

## Csound's Header Block Settings
1. Please make sure that ksmps is set to a value that is equivalent to a power of 2. E.g. values of 16 or 32 will work, 10 won't.

## On Run
1. To get Rt-output you will have to start Jack first from JackCtl or Cadence.
2. If Jack is running, do start Csound.
3. Press the "Run"-button at CsoundQt to start Rt-performance.
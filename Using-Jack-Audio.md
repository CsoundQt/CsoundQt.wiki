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
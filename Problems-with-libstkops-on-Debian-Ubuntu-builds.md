(May 2016, Csound 6.07, CsoundQt 0.9.2.1)
There seem to be serious issues with libstkops.so which hangs CsoundQt once it started.
The temporal solution is to remove the library, for instance:
`sudo rm /usr/local/lib/csound/plugins64-6.0/libstkops.so`
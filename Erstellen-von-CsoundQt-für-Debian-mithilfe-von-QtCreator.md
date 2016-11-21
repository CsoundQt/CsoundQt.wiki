Die Hauptsächlichen Build-Anleitungen sind hier zu finden: [https://github.com/CsoundQt/CsoundQt/blob/master/BUILDING.md](https://github.com/CsoundQt/CsoundQt/blob/master/BUILDING.md), sie sollten aktuell sein. Hier ist eine Schritt-für-Schritt Anleitung für einen Debian-build von Februar 2016 (Debian 8.1, Qt 5.5).

Wir beschreiben hier den Build mithilfe von QtCreator, was vielleicht am einfachsten ist. Man kann aber auch Komandozeilen-Werzeuge dafür verwenden (vergleiche zum Beipiel nightly_build.py script).

#### Basis-Version
* Csound muss schon installiert sein. Ich verwende einen Csound-build der folgendermaßen erzeugt wurde: [https://github.com/csound/csound/blob/develop/BUILD.md](https://github.com/csound/csound/blob/develop/BUILD.md).
* Lade den neuesten QtCreator von [http://www.qt.io/download](http://www.qt.io/download) herunter und installiere ihn. Wähle unter „Eigenschaften“ (Rechtsklick auf die entpackte Datei) "Programm", um es starten zu können.
* Wähle im QtCreator Neues Projekt > Projekt importieren > Git Clone. Füge https://github.com/CsoundQt/CsoundQt.git als Repository ein. Gehe auf „weiter“ und lade die CsoundQt-sources von git herunter.
* Wenn das Herunterladen beendet ist, deaktiviere im QtCreator "Shadow Build" unter Projekte > Build Einstellungen > Allgemein. Wähle "Release" statt "Debug" es sei denn, Du möchtest CsoundQt weiterentwickeln. Passe ggf. die Einstellungschritte/Variablen Deiner Umgebung an.
* Wird das Projekt als .haiku-Projektdatei angezeigt, so schließe das Projekt und wähle aus der Liste der Dateien, die Dir unter „Projekt öffnen“ angezeigt werden, die qcs.pro-Datei aus.
* Wähle Erstellen > Projekt „qcs“ erstellen. Es sollte nun eine Basis-Version von CsoundQt erstellt werden, die nach der Erstellung gestartet werden kann. Sollten sich unter „Build-Probleme“ Fehlermeldungen einstellen, die darauf hindeuten, dass bestimmte Systemkomponenten fehlen, so verzweifele nicht, sondern installiere diese und rufe Dein Qt-Creator-Projekt danach erneut auf, um CsoundQt zu erstellen. 

**Beispiel:** 
Fehlermeldung 1: "cannot find -lGL"

Lösung:
`    sudo apt-get install mesa-common-dev `

Fehlermeldung 2: "libGL.so not found"
 
Lösung: Ich fand folgende Dateien in einem Verzeichnis namens "mesa" auf meinem Computer:  

/usr/lib/x86_64-linux-gnu/mesa/libGL.so.1  
/usr/lib/x86_64-linux-gnu/mesa/libGL.so.1.2.0


Ich installierte libGL.so in den selben Ordner. Nun sieht dessen Inhalt so aus:  


/usr/lib/x86_64-linux-gnu/mesa/libGL.so  
/usr/lib/x86_64-linux-gnu/mesa/libGL.so.1  
/usr/lib/x86_64-linux-gnu/mesa/libGL.so.1.2.0  




Das Erstellen von CsoundQt  hat geklappt, wenn ein grünes Feld angezeigt wird.
Ist CsoundQt nun lauffähig, so führe noch einen letzten Schritt aus, die abschließende Installation in Deinem System: Gehe in Terminal zum „bin“ Ordner, in dem CsoundQt erstellt wurde. Es sollte eine Makefile-Datei in dem Ordner vorhanden sein. Führe im Terminal den Befehl
`    sudo make install`
 aus. Fertig!

#### Mit RtMidi
Lade die neueste Version von RtMidi von [http://www.music.mcgill.ca/~gary/rtmidi](http://www.music.mcgill.ca/~gary/rtmidi) herunter und plaziere sie im gleichen Ordner in dem Dein CsoundQt Quellcode-Ordner ist.
Entsprechend Deiner Version von RtMidi müsstest Du Deine Versionsnummer in die entsprechende Zeile in der Datei "config.pri" einfügen, zum Beispiel: DEFAULT_RTMIDI_DIRNAME="rtmidi-2.1.1"
Nun entkommentiere die Zeile  CONFIG+=rtmidi in der qcs.pro-Datei und erstelle CsoundQt erneut. Du solltest nun eine lauffähige Version von CsoundQt mit RtMidi Unterstützung erhalten (um es zu überprüfen, gehe in CsoundQt auf Konfigurieren > Realtime MIDI, und schaue, ob Du eines Deiner angeschlossenen Input-Geräte auswählen kannst).

#### Mit PythonQt
Lade die neueste Version von PythonQt von [https://sourceforge.net/projects/pythonqt/files/pythonqt](https://sourceforge.net/projects/pythonqt/files/pythonqt) herunter und entpacke sie in den selben Ordner, in dem schon  Dein CsoundQt und RtMidi Quellcode-Ordner liegen.
Editiere die Datei build/python.prf im PythonQt Quell- Verzeichnis (im QtCreator Projektebaum src->python->python.prf). Ändere es auf die Python-Version, die Du hast, zum Beispiel: unix:PYTHON_VERSION=2.7
Deaktiviere erneut „Shadow Build“ und passe ggf. die Einstellungschritte/Variablen Deiner Umgebung an.
Erstelle das PythonQt.pro-Projekt im QtCreator.
Füge diese Bibliotheken Deinem PATH hinzu, zum Beispiel:
`     cd /etc/ld.so.conf.d/ sudo nano libc.conf`
 Füge hier Deinen Pfad zu Deinen Biblioteken (libs) hinzu, zum Beispiel /home/jh/src/PythonQt3.0/lib, dann führe
`     sudo ldconfig aus.`
Entkommentiere nun die Zeile  CONFIG+=pythonqt im qcs.pro und erstelle CsoundQt. Du solltest nun eine lauffähige Version von CsoundQt mit PythonQt Unterstützung, genannt CsoundQt-d-py-cs6 erhalten. (Um es zu überprüfen, schau ob das Python Scratchpad vorhanden ist wenn Du CsoundQt startest).
Möglicherweise musst Du noch das Python Script Verzeichnis in Konfigurieren > Umgebung auf den src/Scripts Ordner Deiner CsoundQt-Quellen legen.

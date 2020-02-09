The primary science camera at Manastash Ridge Observatory is an Andor CCD camera called Evora. The user interface for the camera is also called Evora, and is started by running gui/photoAquasitionGUI.py.

Note that doc/ contains Tristan's guide for Developer guide, along wit manufacturer SDK documentations

### Software Notes

Evora is started with gui/

Note that the old version of wxPython (wxgtk3.0) is required, not the current version (v4.x) wxPython, which is called Phoenix and represents a major overhaul of the package.

### Unused Software

- etc: Example(?) files. Part of an initial upload of many files from Andor, denoted by "uplaod" from here on out.
- examples/console: Andor example programs demonstrating use of the SDK ("uplaod")
- filter: Release version of the TelescopeServer, then called fw_server.py (fw=filter wheel)
- include: initial try to swig Andor drivers
- lib: Andor libraries ("uplaod")
- reductions: only contains logfile and header script from previous TCS and Camera (GTCC and Spyder)
- script: Andor scripts ("uplaod")
- src/driver: Andor Linux PCI driver and associated files ("uplaod")
- various files associated with the initial "uplaod" of Andor software  

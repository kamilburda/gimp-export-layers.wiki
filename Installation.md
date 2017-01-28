Contents
--------

1. [Requirements](#requirements)
2. [Windows](#windows)
3. [Linux](#linux)
4. [OS X](#os-x)
5. [Upgrading to 3.0](#upgrading-to-3.0)


Requirements
------------

* GIMP 2.8 or later
* Python 2.7 or later from the 2.7.x series


Windows
-------

Make sure you installed GIMP with support for Python scripting.

Copy the `export_layers.py` file and the `export_layers` folder to
`[your home folder]\.gimp-[GIMP version]\plug-ins`.
Example: `C:\Users\khalim\.gimp-2.8\plug-ins`


Linux
-----

Copy the `export_layers.py` file and the `export_layers` folder to
`[your home folder]/.gimp-[GIMP version]/plug-ins`.
Example: `/home/khalim/.gimp-2.8/plug-ins`

If necessary, make `export_layers.py` executable, e.g. from the terminal:

    chmod +x "export_layers.py"


OS X
----

Copy the `export_layers.py` file and the `export_layers` folder to
`[your home folder]/Library/Application Support/GIMP/[GIMP version]/plug-ins`.
Example: `/Users/khalim/Library/Application Support/GIMP/2.8/plug-ins`

If necessary, make `export_layers.py` executable, e.g. from the terminal:

    chmod +x "export_layers.py"

GIMP for OS X may have Python 2.6 bundled, which will not work with this
plug-in, since Python 2.7 is required.

To check if the correct version of Python is installed, start GIMP and go to
Filters -> Python-Fu -> Console. The console must display "Python 2.7" or later
from the 2.7.x series. If not, install Python 2.7, open
`/Applications/Gimp.app/Contents/Resources/lib/gimp/2.0/interpreters/pygimp.interp`
and change its contents to the following:

    python=/usr/bin/python
    /usr/bin/python=/usr/bin/python
    :Python:E::py::python:


Upgrading to 3.0
----------------

Due to numerous significant changes in the plug-in in version 3.0, make sure you
do a complete reinstall when upgrading from an earlier version to 3.0:
1. Reset settings by pressing the "Reset Settings" button.
2. Remove the `export_layers.py` file and the `export_layers` folder from the
installation folder.
3. Run GIMP (so that GIMP "forgets" about the plug-in).
4. Install the new version.

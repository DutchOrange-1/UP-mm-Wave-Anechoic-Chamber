# mmWave Chamber at [CEFIM](https://www.up.ac.za/carl-emily-fuchs-institute-for-microelectronics-cefim).
|  |  |
| :---: | :---: |
| ![Alt text 1](./docs/images/Chamber1.jpeg) | ![Alt text 2](./docs/images/chamber2.jpeg) |
| *View of enclosed mm chamber* | *WR15 (incorrect) Horn* |

Where: Carl Emily Fuchs Institute for Microelectronics ([CEFIM](https://www.up.ac.za/carl-emily-fuchs-institute-for-microelectronics-cefim))
What: mm Wave Chamber
Why: To Automatize data collection through the azimuth and vertical planes to generate 3D field patterns. 
Who: The Kimlings
<br>
<!-- This program made use of code inspired by [SitwalaM](https://github.com/SitwalaM/cefim_vna_beagle).  -->

# Background
Please read this document on [planning](./Testing/planning/ConceptPlanning.MD). 
Regarding the progression of this prject, please see [This Document on the progression](./docs/progression.md)

# Installation of Program:
Python, with the following packages. 
```
python -m pip install PySide6 libximc pyvisa numpy pandas matplotlib pyqtgraph scikit-rf pycaw comtypes
```

# Brief workings of program
In Main run the ``chamber_scan_ui.py`` which plots the data and has added features. 
In Main, run the ``Chamber_ui.py`` - OLD.  

# Possible features to add:
- Phase compensation during calibration. 
    * During calibration, with a standard antenna, the azimuth plane could be turned, resulting in the receiving antenna having a changing phase. This can be measured during calibration, so that the following tests are compensated. 
- Library of Pre calibrated horn antennas. 
- Simple exporting of all data files as one large ZIP. 

# Motor controls
Current the motors can be controlled / tested using [XILab](https://files.xisupport.com/Software.en.html). This is the GUI of [libximc](https://doc.xisupport.com/en/8smc5-usb/8SMCn-USB/Programming.html). This should be easily implemented with their [python section](https://doc.xisupport.com/en/8smc5-usb/8SMCn-USB/Programming/Programming_guide/Working_in_Python.html), which is made for the **8SMC5**, but we have the **8SMC4** [-datasheet body-](http://vicon-se.ru/uploads/filemanager/catalog/8smc5/8smc5-usb-b9-2-vs-8smc4-usb-b9-2.pdf), the [docs](https://doc.xisupport.com/en/8smc5-usb/8SMCn-USB/Programming/8SMC1-USBhF_software_compatibility.html) do discuss that they should be compatible. Follow the [installation](https://doc.xisupport.com/en/8smc5-usb/8SMCn-USB/Programming/Programming_guide/Working_in_Python.html) of it. 
<br>
[General Product Range, data sheets, and programming manuals](https://www.standa.lt/products/catalog/motorised_positioners?item=525), User Manual page 43 contains the content regarding the DSub Connector. Pg 113 is the analog input content. Note that the HDB-26 (Female) connector must be used for the analog input.
<br>
<!-- ![Alt text 1](./docs/images/Dsub_Pinout.png)  -->
<br>

Example scripts can be found [here](https://doc.xisupport.com/en/8smc5-usb/8SMCn-USB/Programming/XILab_scripts.html). Several examples can be found [here](https://github.com/Standa-Optomechanics/libximc/blob/dev-3.0/examples/test_Python/standardtest/testpython.py). <br>
In the end, this [documentation](https://colab.research.google.com/drive/1xJawpc-0CIZLDlwkefzSgWrAyBVSlaMl#scrollTo=44139bb1) will be used. <br>
The two motors part numbers can be found through XIlab. And through testing it was found that the azimuth has a resolution of 0.01 degrees per step. and elevation has a resolution of 0.0607 deg / step. 

# Common issues:
##  DLL load failed while importing QtCore: The specified procedure could not be found.
This implies that `Windows cannot load the Qt6 native DLL correctly`. Or in other words a `Windows DLL dependency conflict.`
<br>
The fix seems to be, to make a venv from miniconda3 only:
```
C:\Users\me\miniconda3\python.exe -m venv .venv
```

## Error connecting to VNA - pyvisa
The easiest fix, was to use the lower level manager, this included changing:
```py
import pyvisa
>>
rm = pyvisa.ResourceManager()
>>
to
<<
rm = pyvisa.ResourceManager("@py")
<<
```
Additionally make sure its installed:
```
python -m pip install -U pyvisa pyvisa-py
```

## PC cant speak to VNA 
Make sure to check the following settings 
![Project diagram](./docs/images/DoTheseSettings.png)

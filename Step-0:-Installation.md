**NOTE:** This is work in progress and not complete yet!!!

## Warning!

**NOTE:** The correct installation of all parts might be the hardest part of this tutorial and the key factor to success :+1:. Please try to stick to this instructions and especially **DO NOT MIX 32 bit and 64 bit versions of tools** to be installed. I recommend to use 32 bit versions for all components even on a 64 bit Windows (e.g. Java + 32 bit + Python 32 bit + Robot Framework 32 bit etc.) No guarantee for the use of 64 bit components!  

This How-To is for Windows 7 & Windows 8.1. For other Windows versions (e.g. XP) at least the screenshots of calculator and his buttons have to be changed.

**TODO:** This was made on German Windows version, but adjusting to English version requires only a little change and is described [below](#adjusting-for-english-windows-version).

## Prerequisites

You will need the following components to be installed on your 32bit or 64bit test machine to get all three steps of the tutorial working:

- Java 1.8.0_05 JRE or JDK
- Jython 2.7 beta3
- Python 2.7.3
- Robot Framework 2.8.7
- SikuliX 1.1.0

Earlier versions of this components may work, too - but we want this to be uptodate, don´t we?

## Installation Instructions

1. Install Java & add it to PATH
2. Install SikuliX & add it to PATH
3. Install Jython & add it to PATH
4. Install Robot Framework twice (once for Python, once for Jython)
  Yes man, really!
5. Install IntelliJ IDEA IDE (optional)

#### 1. Installing Java

1. Download [(jre-8u31-windows-i586.exe - 29.02 MB)](http://download.oracle.com/otn-pub/java/jdk/8u31-b13/jre-8u31-windows-i586.exe) from [Oracle Website](http://www.oracle.com/technetwork/java/javase/downloads/jre8-downloads-2133155.html)
2. Double click downloaded .exe & follow the instructions
3. Add Java to system environment variable PATH (TODO: How-To)

#### 2. Installing SikuliX 1.1.0

1. Download [sikulixsetup-1.1.0.jar](http://nightly.sikuli.de/sikulixsetup-1.1.0.jar)
2. Put it for example in ```C:\SikuliX_110```. Let´s call this ```~your_path_to~\SikuliX_110``` from now on.
3. Doubleclick downloaded .jar or alternatively in console cd into ```~your_path_to~\SikuliX_110``` and type ```java -jar sikulixsetup-1.1.0.jar``` and follow the installation instructions - I suggest to install all available options. After installation your SikuliX folder content should look like this ![SikuliX folder content after installation](https://github.com/Tset-Noitamotua/Sikuli-and-Robot-Framework-Integration/blob/Windows-8.1/documentation/images/SikuliX_Home.png)
4. Create a system environment variable ```SIKULIX_HOME``` with the value ```~your_path_to~\SikuliX_110\``` (NOTE the \ at the end). Then to your PATH variable add this ```%SIKULIX_HOME%;%SIKULIX_HOME%libs```




To be continued ...

## Adjusting for English Windows version

On English Windows version you will have to make a new screenshot of your calculator and replace CalcApp.png in all three step_x folders AND in all three folders in calc.py you will have to replace the string "Rechner" with "Calculator". To do that in each calc.py search the line ```calcApp = App("Rechner")``` and change it to ```calcApp = App("Calculator")```.
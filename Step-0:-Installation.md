**NOTE:** This is work in progress and not complete yet!!!

This How-To is for Windows 7 & Windows 8.1. For other Windows versions (e.g. XP) at least the screenshots of calculator and his buttons have to be changed. Moreover this was made with a German Windows version but adjusting to English version requires only little change and is described [below](#adjusting-for-english-windows-version).

## WARNING!

The correct installation of all components might be the hardest part of this tutorial and the key factor to success :+1:.

Please try to stick to this instructions and especially if you are on a 64-bit system (e.g. Windows 7/8.1 64-bit) **DO NOT MIX 32-bit and 64-bit versions of components** to be installed. For example if you choose Java 32-bit then you will have to use 32-bit Python and Robot Framework as well. If you choose Java 64-bit then you will have to install Python and Robot Framework as 64-bit versions, too!

Users of 32-bit systems can chill at this point - they have no choice and so they can´t do anything wrong :-)

## Prerequisites

You will need the following components (preferably as 32-bit versions) to be installed on your 32-bit or 64-bit test machine AND some system configuration done to get all three steps of the tutorial working:

- Java 1.8.0_05 JRE or JDK
- Jython 2.7 beta3
- Python 2.7.3
- Robot Framework 2.8.7
- SikuliX 1.1.0
- Cofiguration of system environment variables

Earlier versions of above components may work, too - but we want this to be uptodate and easy to support you with possible questions. So if you don´t have to use a specific legacy versions pleas use or update to the above mentioned. If your system allready meets this preconditions then you can skip or just skim the next sections and after checking the [configuration of your system environment variables](#) start with [step 1](#) of the tutorial. 

## Installation Instructions

1. Install Java & add it to PATH
2. Install SikuliX & add it to PATH
3. Install Jython & add it to PATH
4. Install Robot Framework twice (once for Python, once for Jython) ... Yes man, really!
5. Install IntelliJ IDEA IDE (optional)

The following sections will describe each of the installation steps in detail.

#### 1. Installing Java

1. Download [(jre-8u31-windows-i586.exe - 29.02 MB)](http://download.oracle.com/otn-pub/java/jdk/8u31-b13/jre-8u31-windows-i586.exe) from [Oracle Website](http://www.oracle.com/technetwork/java/javase/downloads/jre8-downloads-2133155.html)
2. Double click downloaded .exe & follow the instructions
3. Add Java to system environment variable PATH (TODO: How-To) if it wasn´t done automatically during the installation process.

#### 2. Installing SikuliX 1.1.0

1. Download [sikulixsetup-1.1.0.jar](http://nightly.sikuli.de/sikulixsetup-1.1.0.jar)
2. Put it for example in ```C:\SikuliX_110```. Let´s call this ```~your_path_to~\SikuliX_110``` from now on.
3. Doubleclick downloaded .jar or alternatively in console cd into ```~your_path_to~\SikuliX_110``` and type ```java -jar sikulixsetup-1.1.0.jar``` and follow the installation instructions - I suggest to install all available options. After installation your SikuliX folder content should look like in this [example](https://github.com/Tset-Noitamotua/Sikuli-and-Robot-Framework-Integration/blob/Windows-8.1/documentation/images/SikuliX_Home.png)
4. Create a system environment variable ```SIKULIX_HOME``` with the value ```~your_path_to~\SikuliX_110\``` (note the \ at the end!). Then add ```%SIKULIX_HOME%;%SIKULIX_HOME%libs```to your PATH variable.

```%SIKULIX_HOME%``` we need on PATH to be able to easyly execute ```runsikulix.cmd``` command from console.

#### 3. Installing Jython
todo

#### 4. Installing Robot Framework
todo

#### 5. Installing IntelliJ IDEA 14.02 with Python Plugin

In IntelliJ IDEA (let´s call it IDE from now on) set Jython as project SDK and add sikulixapi.jar and
Lib folder from SikuliX installation (~your_path_to~\SikuliX_110\Lib or ~your_path_to~\SikuliX_110\sikulixapi.jar\Lib) as external libraries to have syntax highlighting and
code completion for both SikuliX and Python/Jython. 

To be continued ...

## Adjusting for English Windows version

On English Windows version you will have to make a new screenshot of your calculator and replace CalcApp.png in all three step_x folders AND in all three folders in calc.py you will have to replace the string "Rechner" with "Calculator". To do that in each calc.py search the line ```calcApp = App("Rechner")``` and change it to ```calcApp = App("Calculator")```.
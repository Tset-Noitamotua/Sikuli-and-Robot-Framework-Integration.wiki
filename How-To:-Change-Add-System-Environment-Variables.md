## How-To: Change/Add System Environment Variables

This applies for Windwos 8.1!

Press Win + s and type env ... then click on "change system environment variables"

![How to find where to edit system environment variables](https://github.com/Tset-Noitamotua/Sikuli-and-Robot-Framework-Integration/blob/Windows-8.1/documentation/images/open_sysenv.png)

Then click on "environment variables"

![System Properties](https://github.com/Tset-Noitamotua/Sikuli-and-Robot-Framework-Integration/blob/Windows-8.1/documentation/images/sysprop.png)

Click on "new"-button to add new variables or dobbel-click existing variables to change them

![Environment Variables](https://github.com/Tset-Noitamotua/Sikuli-and-Robot-Framework-Integration/blob/Windows-8.1/documentation/images/env_var.png)

To check what you have done press Win + r and type cmd ... then type "echo" (without " ") and the name of the environment variable you added surrounded by % (e.g. echo %path% or echo %classpath%)

![Cmd Example](https://github.com/Tset-Noitamotua/Sikuli-and-Robot-Framework-Integration/blob/Windows-8.1/documentation/images/cmd_exmp.exe.png)
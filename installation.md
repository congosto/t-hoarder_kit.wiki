**SUMMARY**
* [Install t-hoarder_kit](#install-t-hoarder_kit)
  * [Windows environment](#windows-environment)
  * [Linux environment](#linux-environment)

## Install t-hoarder_kit

### Windows environment

- Move in the directory where you want to install t-hoarder_kit and type

      your_directory> git clone https://github.com/congosto/t-hoarder_kit

- Create the keys and store directories

      your_directory> mkdir keys
      your_directory> mkdir store

- Access system properties (control panel / system / advanced system configuration)
 
![variables de entorno](https://user-images.githubusercontent.com/306173/29731290-2d3eb3f2-89e4-11e7-9d9a-4ab8295676e1.PNG)

- Click environment variables and Create a new system variable named **t-hoarder_kit_HOME** which must contain the path of the directory where t-hoarder_kit was installed. For example, if t-hoarder_kit was installed from D:\ the environment variable should contain: D:\t-hoarder_kit

![variables de entorno_2](https://user-images.githubusercontent.com/306173/29732230-fa43df32-89e7-11e7-9a87-2b052e5b64a2.PNG)

- Include in the PATH environment variable the directory where the t-hoarder_kit scripts are installed. For example if t-hoarder_kit was installed from D:\ we should add it to the variable D:\t-hoarder_kit\scripts. Be very careful with the syntax, when adding a directory to the PATH environment variable.It must end in: if it is added by the left or start with: if it is added by the right. The symbol: serves to separate directories and if the syntax is incorrect some programs can not be found by Windows.

![variables de entorno_3](https://user-images.githubusercontent.com/306173/29732350-87cb0ba0-89e8-11e7-8ef6-f31711743a10.PNG)


### Linux environment
 
- Move in the directory where you want to install t-hoarder_kit and type

      your_directory$ git clone https://github.com/congosto/t-hoarder_kit

- Create the keys and store directories

      your_directory$ mkdir keys
      your_directory$ mkdir store

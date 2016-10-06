[![Gwen logo](https://github.com/gwen-interpreter/gwen/wiki/img/gwen-attractor.png)](https://github.com/gwen-interpreter/gwen/wiki/The-Gwen-Logo)

Installation
------------
### Automatic Install through Maven

If you want to use Gwen with Maven and have automatic installation see:
- [Integrating Gwen with Maven](https://gweninterpreter.wordpress.com/2016/10/05/integrating-gwen-with-maven/). 

Otherwise you can install it manually as per the instructions below.

### Installing a Binary Release

Perform the following to manually download and install the latest binary build:

1. Download and install [Java (JRE) 7+](http://www.oracle.com/technetwork/java/javase/downloads/index.html) if you do not already have it installed.
   - You can verify that you have an installation by opening a command prompt and typing `java -version`. If a version higher than 1.7.xx is displayed, then you already have a suitable version of Java and do not need to install another one (unless you wish to upgrade). 
2. Download the gwen-web zip file from the [latest release page](https://github.com/gwen-interpreter/gwen-web/releases/latest)
3. Extract the zip to a desired location on your local drive
   - This will create a `gwen-web-[version]` folder in your unpacked location
   - If you are on a Unix platform, open a command prompt and execute the following command inside the unpacked `gwen-web-[version]` folder to make it executable:
     - `chmod -R u+x .`
4. Gwen-web will use Firefox as the default browser. It is recommended that you install the latest [Firefox ESR](https://www.mozilla.org/en-US/firefox/organizations/) if you run into issues with your current installation or if you do not have Firefox installed. If on the other hand you would like to use a different browser or change the default configuration in any way, then you will need to [configure custom settings](Gwen-Web-User-Guide#configuration-settings).
5. You are now ready to start using Gwen
  - Open a command prompt to your extracted `gwen-web-[version]` folder and type the following command to launch Gwen:
    - Windows: `gwen`
    - Unix: `./gwen`
  - The REPL console will start.
```console 
   __ ___      _____ _ __     _    
  / _` \ \ /\ / / _ \ '_ \   { \," 
 | (_| |\ V  V /  __/ | | | {_`/   
  \__, | \_/\_/ \___|_| |_|   `    
  |___/                            
                                   
Welcome to gwen-web v[version]

INFO - Initialising environment context
INFO - WebEnvContext initialised
INFO - gwen-web.sh 

REPL Console

Enter steps to evaluate or type exit to quit..

gwen>
```
Type `exit` at the gwen prompt to quit.
  - See also: [getting started](Getting-Started)


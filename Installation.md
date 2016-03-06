[![Gwen logo](https://github.com/gwen-interpreter/gwen/wiki/img/gwen-attractor.png)](https://github.com/gwen-interpreter/gwen/wiki/The-Gwen-Logo)

Installation
------------

### Installing a Binary Release

Perform the following to download and install the latest binary build:

1. Download and install [Java (JRE) 7+](http://www.oracle.com/technetwork/java/javase/downloads/index.html)
2. Download the [latest gwen-web release](https://github.com/gwen-interpreter/gwen-web/releases/latest)
3. Extract the zip to a desired location on your local drive
   - This will create a `gwen-web-[version]` folder in your unpacked location
   - If you are on a Unix platform, open a command prompt and execute the following command inside the unpacked `gwen-web-[version]` folder (to make the package executable):
     - `chmod -R u+x .`
4. Gwen-web will use Firefox by default ([Firefox ESR](https://www.mozilla.org/en-US/firefox/organizations/) is recommended for organisations). If you would like to use a different browser or change the default configuration, then you will need to [configure your settings](Gwen-Web-User-Guide#configuration-settings)
5. Start using Gwen-Web
  - Open a command prompt to your extrated `gwen-web-[version]` folder and type the following command to launch Gwen-Web:
    - Windows: `gwen`
    - Unix: `./gwen`
  - The REPL console will start.
``` 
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


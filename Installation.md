[![Gwen logo](https://github.com/gwen-interpreter/gwen/wiki/img/gwen-attractor.png)](https://github.com/gwen-interpreter/gwen/wiki/The-Gwen-Logo)

Installation
============

## Prerequisites:
- A Web browser (Chrome, Firefox, IE, or Safari)
- A Java runtime
  - You can verify that you have Java by opening a command prompt and typing `java -version`.  
  - [Download and install Java](https://www.java.com/en/download/) if you do not have it
    - gwen-web v2.x will require Java 8
    - gwen-web v1.x will require Java 7+ 

To install the Gwen Web engine, follow the instructions in one of the following methods:
- [Download a Gwen Workspace (recommended)](#create-a-workspace)
- [Install it Manually](#install-it-manually-yourself)
- [Integrate it with Maven](#automatic-install-through-maven)

## Installing a Binary Release

### Download a Gwen Workspace

> This is the recommended way to install Gwen

A downloadable [Gwen Workspace](https://gweninterpreter.wordpress.com/2017/12/18/gwen-workspaces/) will self install and configure Gwen to execute consistently on any user workstation or build server and facilitate easy updating. This method is ideal for web automation teams wanting to share their work with each other in Git and who need an easy way to execute their Gwen suite on any machine and target different environments.

1. Download the `gwen-workspace.zip` file from the [latest release page](https://github.com/gwen-interpreter/gwen-web/releases/latest)
2. Extract the zip file into a directory. This will create a `gwen-workspace` folder in your unpacked location.
   - If you are on a Unix platform, open a command prompt and execute the following command inside the `gwen-workspace` folder to make the scripts executable:
     - `chmod u+x gwen*`
3. [Start using your Gwen workspace](https://gweninterpreter.wordpress.com/2017/12/18/gwen-workspaces/)
 
OR..

### Install it manually yourself

Perform the following to manually download and install the latest binary build:

1. Download the `gwen-web-[version].zip` file from the [latest release page](https://github.com/gwen-interpreter/gwen-web/releases/latest)
2. Extract the zip to a desired location on your local drive. This will create a `gwen-web-[version]` folder in your unpacked location.
   - If you are on a Unix platform, open a command prompt and execute the following command inside the `gwen-web-[version]` folder to make the scripts executable:
     - `chmod u+x {,bin/}gwen*`
3. Configure your target browser as described in [runtime settings](Runtime-Settings) 
4. [Start using Gwen](Getting-Started)

## Automatic Install through Maven

If you you would like to integrate Gwen with Maven, see:
- [Integrating Gwen with Maven](https://gweninterpreter.wordpress.com/2016/10/05/integrating-gwen-with-maven/)



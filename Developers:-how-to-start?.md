# Developers: How to start?

Some basic guidelines for setting your development environment.

## Install a Java Development Kit (JDK)

The current JDK used in this project is OpenJDK 15 packaged by [AdoptOpenJDK](https://adoptopenjdk.net/).

The recommended tool for managing your installation of the JDK is [SDKMAN](https://sdkman.io/). So, [download and install](https://sdkman.io/install) SDKMAN!

It should work **even on Windows**, through the [Window Subsystem for Linux](https://docs.microsoft.com/en-us/windows/wsl/install-win10) (WSL), but you can also install it manually, [downloading the Window installer](https://adoptopenjdk.net/releases.html?variant=openjdk15&jvmVariant=hotspot) from the AdoptOpenJDK site.

If you are using SDKMAN, type the following commands for downloading and install the OpenJDK:

1. List the avaliable JDKs
    ```ShellSession
    $ sdk list java
    ================================================================================
    Available Java Versions
    ================================================================================
     Vendor        | Use | Version      | Dist    | Status     | Identifier
    --------------------------------------------------------------------------------
     AdoptOpenJDK  |     | 15.0.2.j9    | adpt    |            | 15.0.2.j9-adpt      
                   |     | 15.0.2.hs    | adpt    |            | 15.0.2.hs-adpt      
                   |     | 13.0.2.hs    | adpt    | local only | 13.0.2.hs-adpt      
                   |     | 13.0.0.j9    | adpt    | local only | 13.0.0.j9-adpt      
                   |     | 12.0.2.hs    | adpt    | local only | 12.0.2.hs-adpt     
    ...
    ```
1. Install the latest OpenJDK 15
    ```ShellSession
    $ sdk install java 15.0.2.hs-adpt
    
    Downloading: java 15.0.2.hs-adpt
    
    In progress...
    
    ######################################################################### 100,0%
    ######################################################################### 100,0%
    
    Repackaging Java 15.0.2.hs-adpt...
    
    Done repackaging...
    
    Installing: java 15.0.2.hs-adpt
    Done installing!
    
    Do you want java 15.0.2.hs-adpt to be set as default? (Y/n): n
    ```
1. Use the installed JDK
    If you didn't set it as your default JDK (as I did in the previous step), you have to activate it in your shell when you need it:
    
    ```ShellSession
    $ sdk use java 15.0.2.hs-adpt
    
    Using java version 15.0.2.hs-adpt in this shell.
    ```

    If you want, with SDKMAN you can [automate the activation](https://sdkman.io/usage#env) of a specific JDK when you enter in a directory.

## Clone the repository

Using Git (install git if you didn't already):

```ShellSession
$ git clone git@github.com:benfante/music-collection.git
Cloning into 'music-collection'...
remote: Enumerating objects: 8, done.
remote: Counting objects: 100% (8/8), done.
remote: Compressing objects: 100% (8/8), done.
remote: Total 8 (delta 1), reused 0 (delta 0), pack-reused 0
Ricezione degli oggetti: 100% (8/8), 5.38 KiB | 5.38 MiB/s, done.
Risoluzione dei delta: 100% (1/1), done.
```

Then go to the project directory:

```ShellSession
cd music-collection
```

If didn't installed Git, you usually can clone a repository using your preferred IDE. For example, using NetBeans:

1. Click on the `Team\Git\Clone...` menu
1. Fill the dialog window with the appropriates values:
![NetBeans Git Clone dialog](https://raw.githubusercontent.com/wiki/benfante/music-collection/images/NetBeansGitClone.png)
1. Next/Next/Finish buttons...
1. Scan the repository for projects: it should found the `music-collection-fx` Maven project.

## Build the project

You can build the project using the built-in Maven wrapper.

1. Go to the project main folder (the one with the `pom.xml` inside):
    ```ShellSession
    $ cd music-collection-fx
    ```
1. Build the project
    ```ShellSession
    $ ./mvnw clean install
    [INFO] Scanning for projects...
    [INFO] 
    [INFO] ----------< com.benfante.musiccollection:music-collection-fx >----------
    [INFO] Building music-collection-fx 1.0-SNAPSHOT
    [INFO] --------------------------------[ jar ]---------------------------------
    [INFO] 
    ...
    [INFO] ------------------------------------------------------------------------
    [INFO] BUILD SUCCESS
    [INFO] ------------------------------------------------------------------------
    [INFO] Total time:  0.717 s
    [INFO] Finished at: 2021-02-05T12:09:50+01:00
    [INFO] ------------------------------------------------------------------------
    ```

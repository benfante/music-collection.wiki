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
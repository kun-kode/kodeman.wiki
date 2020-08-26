<html>

# **KodeMan Installation**
<br> 

## **Have you installed KodeMan to your device? If your answer is yes, let's check again your steps. Else, you may want to read our guide**
<br>

**Warning: KodeMan will work only on 64 bit OS, the 32 bit OS will no longer support by Windows and some common Linux distributions**
<br>
 
### _First: Download KodeMan from GitHub, Google Drive_
<br>

Well, this is the **important step**, you must clone our repository from GitHub. Also, you can find our stable version or build some testing and older version with some custom features.
<br>

We wouldn't recommend you download KodeMan from untrusted sites. You can download KodeMan from [KodeLang](https://kodelang.dev/) or from [KodeMan homepage](http://kodeman.cf)
<br>

### _Second: Download Java SE Development Kit 11 or newer_
<br>

KodeMan requires you the Java SE Development Kit 11 or newer version to execute KodeMan correctly, because KodeMan is written from Java with more than 70%, 30% left is command files. 
<br>

- For Windows, install it by downloading Oracle JDK 11 or OpenJDK 11, as well.
<br>

- On Linux, use 'sudo' privileges with your package manager and OpenJDK 11 or download Oracle JDK
<br>

Then, you must export the Java SE Development Kit path to the environment variable:
<br>

- In Windows, [follow here ](https://mkyong.com/java/how-to-set-java_home-on-windows-10/)
<br>

_Thank Mkyong for the post_
<br>
- In Linux, use an editor then add these lines into ~/.bashrc:
<br>

`export JAVA_HOME=#path to your installed or downloaded Java`
<br>

`export PATH=$PATH:$JAVA_HOME/bin`
<br>

For example, I use Oracle JDK 11 at /home/kun/JSE-11, so these lines will be:
<br>

`export JAVA_HOME=/home/kun/JSE-11`
<br>

`export PATH=$PATH:$JAVA_HOME/bin`

### _Third: Clone KodePas_
<br>

You must clone KodePas from GitHub server, the newest version (I guess you need to clone it when it is stable) or download ZIP package from GitHub. 
<br> 

You also need to install [Free Pascal](https://www.freepascal.org/) to use KodePas. KodePas uses Free Pascal to build this SDK
<br>
 
Then,export KodePas into PATH environment variable:
<br>

- For Windows, add your path to `bin` folder of KodePas.
<br>

My example: C:/Users/Kun/Downloads/kodepas/bin
<br>

- For Linux, type to ~/.bashrc this line:
<br>

`export PATH=$PATH:#path to kodepas/bin`
<br>

Example: `export PATH=$PATH:/home/kun/kodepas/bin`
<br>

**You also need to install `wget`, `curl`, `nodejs`, `ttf-opensans`, `zip`, `unzip` for Linux distributions**
</html>
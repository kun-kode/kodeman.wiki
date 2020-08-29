# KodeMan Installation - GNU/Linux
## Warning
Only work with x64 Operating System (except you are using a custom KodeMan version)
<br>
You also need KodePas with Kode Team agreement (we are in testing)
<br>
This guide can work with Unix-like (BSD) and Unix-based (OS X)
## Dependencies 
Free Pascal Compiler 3.04 or newer (`fpc`)
<br>
[Oracle JDK 11.08](https://www.oracle.com/java/technologies/javase-jdk11-downloads.html) or OpenJDK 14 
<br>
cURL (`curl`)
<br>
UXTerm (`xterm`) (sorry if it is not displayed in the software)
<br>
WGet (`wget`)
<br>
ZIP Tools (`zip`, `unzip`)
<br>
NodeJS (`nodejs`)
<br>
Open Sans Font (`ttf-opensans`) (optional)
## Installation
**Step 1: Download KodeMan, KodePas and dependencies**
- Use `git` to download KodeMan source or download KodeMan executable files [here](https://drive.google.com/drive/folders/1pxSzECOvd-QOrxCEDCTbjjKeg0l_E0Vk?usp=sharing)
- Download and install the dependencies above by using `yum`, `dnf`, `apt`, `pacman` or any other package manager

**Step 2: Export KodeMan, KodePas variables**
- Open your Terminal Emulator
- Use an editor for /etc/environment like `nano`, `vim`, `gedit` and `vi` 
- Add these lines into your file: 
`JAVA_HOME=<path to JDK>`
<br>
`PATH=$PATH:$JAVA_HOME/bin:<path to KodePas>/bin`
# KodeMan Installation – Windows
## Warning
Only x64-based Windows Operating System will work (except you are using a custom KodeMan version)
<br>

KodeMan will only work with KodePas. You will need Kode Team agreement (we are in testing)

## Dependencies

[Free Pascal Compiler](https://www.freepascal.org/download.html) 3.04 or newer
<br>
 
[Oracle Java Development Kit 11.08](https://www.oracle.com/java/technologies/javase-jdk11-downloads.html) or newer (can use [OpenJDK 14](https://jdk.java.net/14/) instead)
<br> 

[Open Sans Font](https://fonts.google.com/specimen/Open+Sans) (optional)
<br>

ZIP tools (`zip`,`unzip`) (installed)
<br>

WGet (`wget`) (installed)
<br>

cURL (`curl`) (installed)
<br>

[NodeJS](https://nodejs.org/en/download/) (`nodejs`)

## Installation

**Step 1: Download KodePas, KodeMan and dependencies**
<br>

- Clone KodeMan source by using `git` or download KodeMan officially release [here](https://drive.google.com/drive/folders/1pxSzECOvd-QOrxCEDCTbjjKeg0l_E0Vk?usp=sharing)

- Download dependencies by clicking blue words above

**Step 2: Export KodePas, KodeMan**
- Right click on This PC (My Computer) > Properties > Advanced system settings > Environment variables 
- Export `JAVA_HOME` with path to JDK folder
- Export `PATH` with `JAVA_HOME\bin` and `<KodePas path>\bin` 

This is a basic program that opens a session, creates a test database, creates a document, set a simple value and retrieves it again. Also, says "Hello" :-)

Please, follow these steps:

0. You will need Java JDK 1.6+ and IBM Notes 8.5+ installed in your computer.
1. Download the binaries as a ZIP file from [OpenNTF](http://www.openntf.org/main.nsf/project.xsp?r=project/River%20Framework/releases)
2. Unzip it 
3. You should download this file (GettingStarted.java) in the same folder where 
   the Jar files were unzipped (river-core, river-utils, etc.).
4. Open a Command Prompt (Windows) and reach that folder.
5. To compile it, just use this command:   
   javac -cp .\*;C:\IBM\Notes\jvm\lib\ext\Notes.jar GettingStarted.java
6. To execute it:
   java -cp .;.\*;C:\IBM\Notes\jvm\lib\ext\Notes.jar GettingStarted mypassword

Of course, you must change the location of Notes.jar, depending where you 
installed IBM Notes. Also, 'mypassword' is the password that you are using to 
open IBM Notes. More precisely, the password to open your ID file.



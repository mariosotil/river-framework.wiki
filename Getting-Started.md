This is a basic program that opens a session, creates a test database, creates a document, set a simple value and retrieves it again. Also, says "Hello" :-)

Please, follow these steps:

- You will need Java JDK 1.6+ and IBM Notes 8.5+ installed in your computer.
- Download the binaries as a ZIP file from [OpenNTF](http://www.openntf.org/main.nsf/project.xsp?r=project/River%20Framework/releases)
- Unzip it 
- You should save this code as GettingStarted.java in the same folder where the binaries files were unzipped.
```java
import lotus.domino.NotesThread;

import org.riverframework.River;
import org.riverframework.core.DefaultDatabase;
import org.riverframework.core.Session;

public class GettingStarted {

	public static void main(String[] args) {
		// This is an arbitrary name for the test database. 
		final String filepath = "river-getting-started.nsf";
		
		// The password from your current ID is the only command line parameter. 
		String password = args[0];

		// Opening a IBM Notes local session
		NotesThread.sinitThread();
		Session session = River.getSession(River.LOTUS_DOMINO, null, null, password);
		System.out.println("Session opened for " + session.getUserName());

		// Checking if the test database exists
		DefaultDatabase database = session.getDatabase(DefaultDatabase.class, "", filepath);
		// If not exist, we create a new one
		if (!database.isOpen()) database = session.createDatabase(DefaultDatabase.class, "", filepath);
		System.out.println("Database opened with the name " + database.getName());

		// Creating a new document. Saving its ID.
		String id = database.createDocument().setField("Greetings", "Hello World!").save().getObjectId();
		System.out.println("Document created");
		
		// Retrieving the document again with this id and say hello :-)
		System.out.println("River Framework says " + database.getDocument(id).getFieldAsString("Greetings"));

		// *** Closing the session
		River.closeSession(River.LOTUS_DOMINO);
		NotesThread.stermThread();
		System.out.println("Done.");
	}
}
```
- Open a Command Prompt (Windows) or Terminal (Linux) and open that folder.
- To compile it, just use this command: `javac -cp .\*;C:\IBM\Notes\jvm\lib\ext\Notes.jar GettingStarted.java`
- To execute it: `java -cp .;.\*;C:\IBM\Notes\jvm\lib\ext\Notes.jar GettingStarted mypassword`

Of course, you must change the location of Notes.jar, depending where you 
installed IBM Notes. Also, 'mypassword' is the password that you are using to 
open IBM Notes. More precisely, the password to open your ID file.



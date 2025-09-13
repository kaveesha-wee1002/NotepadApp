Notepad App (Java Swing)

A simple Notepad-like text editor built in a single Java file using Swing.
It allows opening, editing, and saving plain text files with a basic GUI.

⸻

Features
	•	Text editing area (with scroll bar)
	•	File → Open (load files)
	•	File → Save (save files)
	•	File → Exit (close app)

⸻

Components Used
	•	JFrame, JTextArea, JScrollPane
	•	JMenuBar, JMenu, JMenuItem
	•	JFileChooser
	•	Java I/O (BufferedReader, BufferedWriter, FileReader, FileWriter)

(All code is in src/Notepad.java — single-file design.)

⸻

Setup Instructions

1.	Clone the repository
     git clone https://github.com/your-username/notepad-app.git
     cd notepad-app/src

2.	Compile the program
     javac Notepad.java

3.	Run the program
     java Notepad

Database Setup
	•	No database is required for this project.
	•	The mention of database setup is only part of the assignment template.
	•	This app is fully file-based and works with plain text files.

⸻

Assumptions & Notes
	•	Recommended file type: .txt.
	•	Saving overwrites existing files without confirmation.
	•	Uses system default encoding (UTF-8 recommended).
	•	Error dialogs appear via JOptionPane.
	•	Tested on Java 8+ (Windows, macOS, Linux).

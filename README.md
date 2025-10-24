# Java File I/O - Notes App

## Objective 

Create a text-based notes manager using **Java File I/O**, allowing users to **add and view notes** with file read/write functionality.

---

## Tools 

- **Language:** Java
- **IDE:** VS Code
- **Execution** Terminal / Command Prompt

---

## Features

1. **Add Note**  
   - Users can type a note and save it to a text file (`notes.txt`).  
   - Notes are appended, so previous notes are not overwritten.  

2. **View Notes**  
   - Users can view all previously saved notes.  
   - Notes are read from the file **line by line**.  

3. **Exit**  
   - Exit the application safely.

---

## How to run

1. Compile the Java files:
    ```bash
    javac JavaNotesApp/NotesApp.java
    ```
2. Run the Program:
    ```bash
    java JavaNotesApp/NotesApp
    ```

3. Follow the menu to perform operations:
    ```text
        <--- Java File I/O - Notes App --->
    Select an option to perform task.
    1. Add Note
    2. View Notes
    3. Exit
    Enter your choice---: 1
    Enter your note (type 'END' on a new line to finish): 
    Hi, my name is Rohan Gusain, and I'm from Pauri, Uttarakhand.
    END
    Note added successfully.
    -----------------------------------------
    Select an option to perform task.
    1. Add Note
    2. View Notes
    3. Exit
    Enter your choice---: 2
    --- Your Notes ---
    - Hi, my name is Rohan Gusain, and I'm from Pauri, Uttarakhand.
    -----------------------------------------
    ```
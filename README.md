# Theme-Park-Ticketing-System
This python code creates a simple ticketing system GUI using Tkinter and sqlite3 as the database.

This program has 4 main functions:
1. Add a new ticket transaction
2. Modify an existing ticket transaction
3. View all the ticket transactions
4. Delete an existing ticket transaction

## Explanation of code
### Importing Libraries
The code begins by importing necessary libraries:
- tkinter: for building the GUI (Graphical User Interface).
- messagebox: for displaying message boxes.
- DateEntry from tkcalendar: for selecting dates in the GUI.
- date from datetime: for handling date objects.
- sqlite3: for interacting with SQLite database.
- random and string: for generating random ticket IDs.
- PIL.ImageTk and PIL.Image: for displaying images in Tkinter.

### Initializing the Main Window ('top')
the main window is initialized with the title 'Main Menu'

### Connecting to the Database
connects to a SQLite database named "ticket_booking_database.db" and creates a cursor object to execute SQL commands.

### Fetching Database and Tickets
- fetches all records from the "ticket" table in the database and stores them in the tickets variable.
- extracts all ticket IDs from the fetched records and stores them in the tickets_id list.

### Displaying Image
opens an image file using PIL, resizes it, converts it to a Tkinter-compatible format, and displays it at the top of the main window.

### Displaying Main Menu Labels and Buttons
- Labels and buttons for different functionalities (New Ticket Transaction, Modify Ticket Transaction, View All Ticket Transactions, Delete Ticket Transaction, and Exit) are created and placed in the main window.

### Defining Functions
Several functions are defined to handle various operations:
- show_message: Displays error or information messages using messagebox.
- get_random_string: Generates a random string of lowercase letters (used for generating ticket IDs).
- NewTicket: Handles the process of creating a new ticket transaction.
- ModifyTicket: Handles modifying existing ticket transactions.
- modify_rows: Subfunction to modify rows within the ModifyTicket function.
- ViewTickets: Displays all existing ticket transactions.
- DeleteTicket: Deletes a selected ticket transaction.

### Mainloop
The top main window enters the Tkinter event loop, waiting for user interactions.

## Things that I have learned
1. how to use Tkinter, sqlite3 and ImageTk
2. subfunctioning in a function
3. destroying the previous, unused windows to keep the screen unclustered

## Things to Improve
1. struggling to valid the date so that the selected date is not earlier than the current date
2. wish that the program looked nicer
3. feel like there was a lot of repetition in the code
4. struggle to add video to the code

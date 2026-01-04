# Library Management System

## Project Description
This program manages library book records.
It allows the user to add, view, search, issue, return, and delete books, with data stored permanently using file handling.
This is a menu-driven Python console application developed as a mini project.

## Features
- Add new books
- View all books
- Search books by ID
- Issue and return books
- Delete book records
- Persistent storage using file handling

## Data Structure Used
- List of Dictionaries

## Concepts Used
- List and Dictionary
- Functions and Classes
- While loop
- If-elif-else conditions
- File handling
- Exception handling
- String methods

## File Handling
- Book records are stored in `books.txt`
- Data is loaded automatically when the program starts
- Changes are saved back to the file

Function to load the data
def load_books(self):
        try:
            with open(self.filename, "r") as file:
                for line in file:
                    if line.strip() == "":
                        continue

                    book_id, title, author, status = line.strip().split(",")

                    self.books.append({
                        "id": int(book_id.strip()),
                        "title": title.strip().title(),
                        "author": author.strip().title(),
                        "status": status.strip().title()
                    })

            print("Book records loaded successfully!")

        except FileNotFoundError:
            print("books.txt not found. New file will be created.")

Function to save the data
def save_books(self):
        with open(self.filename, "w") as file:
            for book in self.books:
                file.write(f"{book['id']},{book['title']},{book['author']},{book['status']}\n")

Function to add the data
def add_book(self):
        try:
            book_id = int(input("Enter Book ID: ").strip())

            # Duplicate ID check
            for book in self.books:
                if book["id"] == book_id:
                    print("Error: Book ID already exists!")
                    return

            title = input("Enter Book Title: ").strip().title()
            author = input("Enter Author Name: ").strip().title()

            self.books.append({
                "id": book_id,
                "title": title,
                "author": author,
                "status": "Available"
            })

            self.save_books()
            print("Book added successfully!")

        except ValueError:
            print("Invalid input! Please enter correct values.")

 Function to view the data
 def view_books(self):
        if not self.books:
            print("No books available.")
            return

        print("\n--- Library Book List ---")
        for book in self.books:
            print(f"ID: {book['id']} | Title: {book['title']} | "
                  f"Author: {book['author']} | Status: {book['status']}")
 
 Function to search the data
 def search_book(self):
        try:
            book_id = int(input("Enter Book ID to search: "))
            for book in self.books:
                if book["id"] == book_id:
                    print("Book Found:", book)
                    return
            print("Book not found.")

        except ValueError:
            print("Invalid Book ID!")

Function to issue the data
def issue_book(self):
        try:
            book_id = int(input("Enter Book ID to issue: "))
            for book in self.books:
                if book["id"] == book_id:
                    if book["status"] == "Issued":
                        print("Book is already issued!")
                    else:
                        book["status"] = "Issued"
                        self.save_books()
                        print("Book issued successfully!")
                    return
            print("Book not found.")

        except ValueError:
            print("Invalid input!")

 Function to return book the data
 def return_book(self):
        try:
            book_id = int(input("Enter Book ID to return: "))
            for book in self.books:
                if book["id"] == book_id:
                    if book["status"] == "Available":
                        print("⚠ Book is already available.")
                    else:
                        book["status"] = "Available"
                        self.save_books()
                        print("Book returned successfully!")
                    return
            print("Book not found.")

        except ValueError:
            print("Invalid input!")

   Function to delete book the data
    def delete_book(self):
        try:
            book_id = int(input("Enter Book ID to delete: "))
            for book in self.books:
                if book["id"] == book_id:
                    self.books.remove(book)
                    self.save_books()
                    print("Book record deleted!")
                    return
            print("Book not found.")

        except ValueError:
            print("Invalid input!")

   Function to display the menu 
   def menu(self):
        while True:
            print("\n====== Library Management System ======")
            print("1. Add Book")
            print("2. View Books")
            print("3. Search Book")
            print("4. Issue Book")
            print("5. Return Book")
            print("6. Delete Book")
            print("7. Exit")

            choice = input("Enter choice (1-7): ").strip()

            if choice == "1":
                self.add_book()
            elif choice == "2":
                self.view_books()
            elif choice == "3":
                self.search_book()
            elif choice == "4":
                self.issue_book()
            elif choice == "5":
                self.return_book()
            elif choice == "6":
                self.delete_book()
            elif choice == "7":
                print("Exiting Library Management System.")
                break
            else:
                print("Invalid choice!")


## How to Run
1. Make sure jupyter notebook is launched
2. Keep `mini project python.ipynb` and `books.txt` in the same folder
3. Run the program 

## Input Guidelines
- Book ID must be numeric and unique
- Title and Author should be text
- Status is automatically managed by the system


## Author
Name: Varshini V
Course: Python Programming

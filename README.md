# University Complaint Management System

A console-based application written in C for recording and managing university student complaints.

## Features

- Add a complaint with complainant, faculty and degree details
- View all complaints
- Search for a complaint by ID
- Update a complaint’s status (new complaints start as “Pending”)
- Delete a complaint

## Concepts Used

- Structures
- Singly linked list
- Pointers and dynamic memory allocation
- Menu-driven programming

## Screenshots

### Home Screen
![Home screen](screenshots/Homescreen.png)

### Add Complaint
![Added complaint](screenshots/added%20complaint.png)

### View Complaints
![View complaints](screenshots/View%20Complaint.png)

### Search Complaint
![Search complaint](screenshots/search%20complaint.png)

### Update Complaint Status
![Update complaint status](screenshots/update%20complaint%20Status.png)

## How to Run

**Using Code::Blocks:** open `complain_ms.cbp`, then select **Build and run** (F9).

**Using GCC:**

```bash
gcc main.c -o complain_ms
./complain_ms
```

## Limitations

- Complaints are kept in memory only and are lost when the program closes.
- Input is not fully validated. Enter numbers for the menu choice and complaint ID, and keep text short.
- Duplicate complaint IDs are not checked.

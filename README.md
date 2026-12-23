# Lost and Found Management System

A desktop app that lets students report and search lost and found items at school. Class XII Computer Science project (2025-26).

## Problem
Paper logbooks and collection boxes are disorganised, hard to search and rarely reunite items with their owners.

## Features
- User registration and login
- Form to report a lost or found item (status, name, description, location)
- Live list of all items with keyword search
- Users can delete only their own reports
- Double-click an item to see all its details

## Built with
- Python
- Tkinter (graphical interface)
- CSV files for storage (`users.csv`, `items.csv`)

## Design
Three layers: presentation (Tkinter GUI), logic and control, and data storage (CSV files). The code is organised into classes such as `LoginPage` and `MainPage`.

## Documentation
Read the full report: `Lost_and_Found_Report.pdf`

## Possible improvements
- Move from CSV to SQLite or MySQL
- Add photos of items
- Hash passwords
- Build a web version

## Team
Group project by five students. Submitted by Shinjini Ghosh.

## My contribution
I worked on the CSV data storage and the search feature of the app.

## What I learned
- Building a GUI with Tkinter
- Storing data in files
- Object-oriented programming

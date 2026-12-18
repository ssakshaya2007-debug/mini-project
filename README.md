# VSWC — College Library Management System

A multi-page Library Management System built with **React + Vite** and a **Node.js + Express** backend with persistent **CSV storage** (`data/*.csv`).

## Pages Implemented

1. **Stu Details** (`/stu-details`) — Manage departments and student details (Department, Year, Section, Class, Order No, Register No, Student Name, and Student ID Card images) saved to `data/students.csv` and `data/departments.csv`.
2. **add book** (`/add-book`) — Register library books (`Book ID` starting from `1`, `Book Name`, `Author`, `Department`, plus optional Category & Shelf) and save them to `data/books.csv`.
3. **view books** (`/view-books`) — View all registered books with their Department, `Available` / `Issued` status, and active borrower enquiry details.
4. **search book** (`/search-book`) — Search books by Book Name, Book ID, Author, or Department and inspect `Available` / `Issued` status.
5. **issue book** (`/issue-book`) — Enter Book Details and Student Details (`Student Name`, `Reg No`, `Dept`, `Class`, `Year`, `Sec`), attach & verify the student's registered ID Card image from Stu Details with a Green Tick (`✓`), and grant issue permission. Marks book `Issued` in `data/books.csv` and logs borrower record in `data/issues.csv`.
6. **return book** (`/return-book`) — Enter the issue details to verify and return an issued book, updating `data/issues.csv` to `Returned` and restoring the book status to `Available` in `data/books.csv`.

## Running the Project

```bash
npm install
npm run dev
```

- Frontend: `http://localhost:5173`
- Backend API & CSV storage: `http://localhost:4000`
- Production build & serve: `npm run build && npm start` (serves both UI and API at `http://localhost:4000`)

# C Programming Assignment Showcase

A clean, responsive, single-page web application designed to display, browse, and copy **20 C Programming Assignment solutions** along with a **Number System Converter Project**.

Created by **Vikash Kumawat** | BCA 1st Semester | Dezyne École College

---

## Features

- **Interactive Program Selector:** Browse through all 20 assignments and Project 1 from a sidebar navigation panel.
- **Code & Output Viewer:** Displays the C source code with automatic line numbers alongside the expected sample output in styled terminal-like windows.
- **One-Click Copy:** Includes a convenient **Copy** button to copy the active program's source code directly to your clipboard.
- **Responsive Design:** Automatically adapts between a sidebar layout on desktop and a horizontal scrollable menu on mobile devices.
- **Dark Mode UI:** Built with a modern slate/sky-blue color palette using CSS custom properties.
- **Zero Dependencies:** Everything (HTML, CSS, JS, code snippets, and outputs) is contained inside a single `index.html` file.

---

## Programs Included

| # | Filename | Topic / Description |
| :--- | :--- | :--- |
| **Program 1** | `Assignment1.c` | Student Marks, Total, Percentage & Division (else-if ladder) |
| **Program 2** | `Assignment2.c` | Check 1, 2, or 3 Digit Number (else-if ladder) |
| **Program 3** | `Assignment3.c` | Television Price & Discount Calculator (Color / B&W) |
| **Program 4** | `Assignment4.c` | Palindrome Number Checker (while loop) |
| **Program 5** | `Assignment5.c` | Prime Number Checker (while loop) |
| **Program 6** | `Assignment6.c` | Print All Armstrong Numbers Within a Given Limit |
| **Program 7** | `Assignment7.c` | Diamond Pattern Printer |
| **Program 8** | `Assignment8.c` | Decimal to Binary Conversion |
| **Program 9** | `Assignment9.c` | Find First and Second Maximum Elements in an Array |
| **Program 10** | `Assignment10.c` | Array Searching (Linear Search & Binary Search Menu) |
| **Program 11** | `Assignment11.c` | Insert a New Element at a Given Position in an Array |
| **Program 12** | `Assignment12.c` | Unique Array Elements Input & Prime Elements Filter |
| **Program 13** | `Assignment13.c` | Number Substring Series (e.g., `124` → `1, 12, 124, 2, 24, 4`) |
| **Program 14** | `Assignment14.c` | Matrix Multiplication with Dimension Validation |
| **Program 15** | `Assignment15.c` | Sorting Algorithms (Selection Sort, Bubble Sort, Insertion Sort) |
| **Program 16** | `Assignment16.c` | 3×3 Matrix Row-wise Sum |
| **Program 17** | `Assignment17.c` | 3×3 Matrix Column-wise Sum |
| **Program 18** | `Assignment18.c` | String Substring Pattern (e.g., `DOG` → `D, DO, DOG, O, OG, G`) |
| **Program 19** | `Assignment19.c` | Reversed Cube Series (`1, 8, 72, 46, 521...`) |
| **Program 20** | `Assignment20.c` | Fibonacci Series Generator |
| **Project 1** | `project.c` | **Number System Converter** (Decimal, Binary, Octal, HexaDecimal) |

---

## How to Use

1. **Download or Clone** the repository containing `index.html`.
2. **Open `index.html`** directly in any modern web browser (Chrome, Edge, Firefox, Safari).
3. Click any **Program** button (or **Project 1**) from the left panel (top bar on mobile) to view its question, C source code, and sample output.
4. Click the **Copy** button in the code window header to copy the code.

---

## Project Structure

```text
.
├── index.html   # Complete web app (UI, styles, scripts, C code & outputs)
└── README.md    # Project documentation
```

---

## Notes on Running the C Programs

Some of the C programs use Turbo C / Windows-specific headers and functions such as `conio.h`, `getch()`, `system("cls")`, `strrev()`, `strupr()`, and `itoa()`, along with `void main()`. For best compatibility when compiling them:
- Use **Code::Blocks (MinGW)**, **Dev-C++**, or **Turbo C++** on Windows.
- On Linux/macOS (GCC), replace `void main()` with `int main()`, remove `conio.h`/`getch()`/`system("cls")`, and use standard C alternatives for string functions.

---

## Author

**Vikash Kumawat**  
BCA 1st Semester — Dezyne École College  
© 2026 Vikash Kumawat. All rights reserved.

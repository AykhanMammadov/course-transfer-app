# Course Transfer Application

## Overview

This project is a simple web application that helps a student plan a transfer from one academic program to another.

My current academic program is:

**Electrical and Electronics Engineering**

The application displays my courses, shows whether each course has been passed, and creates an equivalency table for a selected target program.

## Files

| File | Description |
|---|---|
| `index.html` | Main web application |
| `README.md` | Project documentation |

## Features

- Displays all courses in a table when the page loads
- Shows whether each course is passed or not passed
- Displays the current academic program
- Allows the user to select a target program from a dropdown
- Generates a transfer equivalency table
- Excludes courses that are not passed
- Shows `N/A` if no equivalent course is found

## Course Data

| Course | Passed |
|---|---|
| Physics | Yes |
| Modern Thought | Yes |
| Signals and Systems | Yes |
| Magnetic Waves | Yes |
| Linear Algebra | Yes |
| Statistics | Yes |
| Calculus | Yes |
| Digital Systems | Yes |
| Drones | Yes |
| Embedded Systems | Yes |
| Artificial Intelligence | No |
| Circuit Theory | Yes |
| Electronics | Yes |
| Control Systems | Yes |
| Power Systems | Yes |
| Microprocessors | Yes |

## Equivalency Algorithm

The application uses a simple rule-based equivalency algorithm.

Only courses marked as passed with `"Yes"` are included in the transfer table. Courses marked `"No"` are ignored because they have not been completed yet.

The program checks:

1. Which target program the user selected
2. Which passed course is being compared
3. Whether a reasonable equivalent course exists in the target program

For example:

```javascript
if (course === "Linear Algebra") return "Linear Algebra";
if (course === "Statistics") return "Probability and Statistics";
if (course === "Digital Systems") return "Digital Logic";

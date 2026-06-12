# Simple-Calculator

## Project Overview

This project is a Simple Calculator developed using HTML and CSS. It provides a user-friendly interface that allows users to perform basic arithmetic operations such as addition, subtraction, multiplication, division, and percentage calculations.

The calculator is designed with a modern UI and responsive layout, making it easy to use on different screen sizes.

---

## Technologies Used

### HTML

Used to create the structure of the calculator, including:

* Calculator container
* Display screen
* Number buttons (0-9)
* Operator buttons (+, -, *, /, %)
* Functional buttons (AC, DEL, =)

### CSS

Used to design and style the calculator:

* Centered calculator layout
* Modern button design
* Box shadow effects
* Rounded corners
* Responsive user interface
* Different colors for operator buttons

### JavaScript (Inline Event Handling)

Used to perform calculator operations:

* Append numbers and operators
* Clear display
* Delete last character
* Evaluate mathematical expressions
* Show results

---

## Project Features

### 1. Number Input

Users can enter numbers from 0 to 9 by clicking the corresponding buttons.

### 2. Arithmetic Operations

Supports:

* Addition (+)
* Subtraction (-)
* Multiplication (*)
* Division (/)
* Percentage (%)

### 3. Clear Function (AC)

Removes all values from the display and resets the calculator.

Example:
Before: 25+10

After clicking AC:
Display becomes empty.

### 4. Delete Function (DEL)

Removes the last entered character.

Example:
Before: 1234

After clicking DEL:
123

### 5. Decimal Support

Allows decimal calculations using the "." button.

Example:
10.5 + 5.5 = 16

### 6. Result Calculation (=)

Calculates the entered expression and displays the result.

Example:
15 + 5 = 20

---

## Project Structure

```text
Calculator Project
│
├── index.html
├── style.css
└── README.md
```

### index.html

Contains:

* Calculator layout
* Input display
* Number buttons
* Operator buttons
* Calculator functionality

### style.css

Contains:

* Page styling
* Calculator styling
* Button styling
* Display styling
* Responsive layout

---

## User Interface Design

### Calculator Container

* Positioned at the center of the page.
* Uses Flexbox for alignment.
* Background color: Light Blue (#e3f9ff).

### Calculator Body

* Dark themed design.
* Background color: #2c3e50.
* Rounded corners for a modern appearance.

### Buttons

* Transparent background.
* Shadow effects for a 3D look.
* Hover-friendly design.
* Operator buttons highlighted with a different color.

### Display Screen

* Full-width display area.
* Right-aligned text.
* Large font size for better visibility.

---

## Working Process

### Step 1

User clicks a number button.

### Step 2

The selected number appears in the display.

### Step 3

User selects an arithmetic operator.

### Step 4

User enters another number.

### Step 5

When "=" is clicked, the expression is evaluated using JavaScript's `eval()` function.

### Step 6

The result is displayed on the screen.

---

## Example Calculations

### Addition

```text
10 + 20 = 30
```

### Subtraction

```text
50 - 15 = 35
```

### Multiplication

```text
5 * 8 = 40
```

### Division

```text
100 / 4 = 25
```

### Percentage

```text
50 % 2 = 0
```

---

## Learning Outcomes

Through this project, I learned:

* HTML form elements
* Input fields and buttons
* CSS Flexbox
* CSS Box Shadow
* Responsive web design
* Event handling
* JavaScript expressions
* DOM interaction
* Building interactive web applications

---

## Future Enhancements

* Dark/Light Mode
* Keyboard Support
* Scientific Calculator Functions
* Calculation History
* Better Error Handling
* Mobile Optimization

---

## Conclusion

The Simple Calculator project demonstrates the fundamentals of front-end web development by combining HTML, CSS, and JavaScript to create an interactive and responsive calculator application. This project helped strengthen my understanding of user interface design, event handling, and basic web application development.

**Developer:** Nandini

**Technology Stack:** HTML, CSS, JavaScript

**Project Type:** Front-End Web Application

**Purpose:** Perform basic arithmetic calculations through a clean and responsive user interface.

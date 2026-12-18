# Brocamp Christmas Login Page

A Christmas-themed redesign of the Brocamp Campus student portal login page, created as part of a frontend development competition using only HTML and CSS.

## Project Overview

The objective of this challenge is to redesign the existing Brocamp student login portal from scratch with a creative Christmas theme. The project focuses on responsive design, CSS animations, native HTML form validation and interactive visual effects without JavaScript or external dependencies.

## Project Features

- Christmas-themed user interface.
- Responsive desktop and mobile layouts.
- CSS-only festive light interactions.
- Phone number and password validation.
- Dynamic phone number error message.
- Animated snowfall with focus-based pause and resume behaviour.
- Validation-based login button styling.
- Offline browser compatibility.
- Custom graphics using CSS or inline SVG.

## Technologies Used

- HTML5
- CSS3
- CSS Animations
- CSS Flexbox and Grid
- CSS Pseudo-classes
- Inline SVG
- Native HTML Form Validation

## Design Requirements

### Responsive Layout

- **Desktop (1440px):** Festive panel on the left and login form on the right.
- **Mobile (375px):** Festive panel becomes a header above the login form.

### Colour Palette

| Colour | Hex Code |
|---|---|
| Midnight | `#0B1D3A` |
| Frost | `#EAF4FF` |
| Gold | `#E0A526` |
| Berry | `#9B1B4B` |

Green is not used as a primary colour.

### Login Form

- Phone number field with a `+91` prefix.
- Password field.
- Forgot password link.
- Login button.

### Festive Lights

Two strings of Christmas bulbs provide visual feedback for form validation.

- Both strings remain switched off initially.
- The first string lights up when the phone number is valid.
- The second string lights up when the password is valid.

### Form Validation

- The phone number must contain exactly 10 digits.
- The password must contain at least 8 characters.
- The login button appears disabled until both fields are valid.
- Invalid form details cannot be submitted.

### Error Handling

When an invalid phone number is entered, the following error message is displayed below the phone number field:

> Santa can’t find that number

The error message remains hidden before the user starts typing.

### Snowfall Animation

- Snowfall is created entirely using CSS animations.
- The animation pauses when an input field receives focus.
- The animation resumes when the input field loses focus.

## Competition Restrictions

- Only HTML and CSS are permitted.
- No JavaScript or inline event handlers.
- No external frameworks or libraries.
- No templates or CDN links.
- No external fonts.
- No image files.
- All graphics must be created using CSS or inline SVG.
- Emojis are not considered graphics.
- The page must work offline in Google Chrome.

## How to Run

1. Clone or download this repository.
2. Open the project folder.
3. Open `index.html` in Google Chrome.

No installation, internet connection or additional dependencies are required.

## Learning Objectives

- Improve HTML and CSS fundamentals.
- Explore advanced CSS selectors and pseudo-classes.
- Implement interactive UI behaviour without JavaScript.
- Understand native HTML form validation.
- Create responsive layouts and CSS animations.
- Develop creative designs within technical constraints.

## Project Purpose

This project was created for educational purposes as part of the Brocamp Christmas-themed frontend design challenge. It demonstrates how HTML and CSS can be used to create an interactive and visually engaging login interface without relying on JavaScript.

## Author

**Vishnu Raj R**

Full Stack Developer

Developed as part of the Brocamp Christmas UI Design Challenge.
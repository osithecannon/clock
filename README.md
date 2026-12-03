# Digital Clock with Day of the Week

A clean, responsive digital clock built with HTML, CSS, and vanilla JavaScript. It displays the current day of the week alongside real-time hours, minutes, and seconds inside a dark card over a soft plum-toned gradient background.

## Preview

![Digital Clock Preview](screenshot.png)

> *Replace `screenshot.png` with a screenshot of your running clock in the project folder.*

## Live Demo

- **Live Link:** [View Live Clock](https://your-username.github.io/digital-clock/) *(update with your GitHub Pages, Netlify, or Vercel URL)*

## Features

- **Real-Time Updates:** Automatically syncs with your device's local system clock and updates every second.
- **Day of the Week Indicator:** Displays a two-letter abbreviation (`SU`, `MO`, `TU`, `WE`, `TH`, `FR`, `SA`).
- **24-Hour Format with Leading Zeros:** Formats single-digit hours, minutes, and seconds cleanly (e.g., `08` instead of `8`).
- **Responsive Design:** Scales smoothly across desktop, tablet, and mobile screens.
- **Zero Dependencies:** Built entirely with pure HTML, CSS, and JavaScript—no frameworks or external libraries required.

## Project Structure

```text
digital-clock/
├── index.html       # Markup and clock logic
├── style.css        # Layout, typography, and gradient styling
├── screenshot.png   # Preview image for the README
└── README.md        # Project documentation
```

## Getting Started

1. Clone or download this project folder to your computer.
2. Make sure `index.html` and `style.css` are in the same directory.
3. Open `index.html` in any modern web browser (Chrome, Firefox, Edge, Safari), or run it with a local development server such as VS Code Live Server.

## Customization

- **Background Gradient:** Edit the `background` property on `body` in `style.css` to adjust the angle or colors.
- **12-Hour Clock Format:** In `index.html`, convert `now.getHours()` using `now.getHours() % 12 || 12` if you prefer 12-hour time instead of 24-hour time.
- **Day Labels:** Modify the `DAYS` array in `index.html` if you want three-letter abbreviations (e.g., `"SUN"`, `"MON"`, `"TUE"`).

## Technologies Used

- **HTML5**
- **CSS3** (Flexbox, Media Queries, Linear Gradients)
- **JavaScript (ES6)** (`Date` API, `padStart`, `setInterval`)

## License

This project is open source and available under the [MIT License](https://opensource.org/licenses/MIT).

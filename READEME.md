🎨 Color Play Generator

A fully responsive Color Play Generator built from scratch using HTML, CSS, and Vanilla JavaScript.

This tool generates 8 unique random colors instantly, displays their hexadecimal codes, and allows users to copy them with a single click for use in any design or development project.


📌 Project Overview

Color Play Generator is a lightweight web application that helps designers and developers quickly generate beautiful random color palettes.

The layout is divided into two main sections:

🖌 Left Section – Color Generator Interface

👨‍💻 Right Section – Developer Information Card

This project was built completely from scratch without using any external frameworks or 
libraries.


✨ Features

🎨 Generate 8 random colors at once

🔢 Displays hex color codes

📋 One-click copy to clipboard

💻 Clean and responsive UI

⚡ Fast and lightweight

🧑‍💻 Developer profile section


🛠 Technologies Used

HTML5 – Page structure

CSS3 – Styling and layout (Flexbox)

JavaScript (Vanilla JS) – Color generation & interactivity


📂 Project Structure
Color-Play-Generator/
│
├── index.html
├── style.css
├── script.js
└── README.md


⚙️ How It Works
1️⃣ Random Color Generation

JavaScript generates a random hexadecimal color code.

It selects 6 random characters from:

0123456789ABCDEF

Adds # at the beginning to create a valid hex color.

Example output:

#3FA9F5
#FF5733
#1ABC9C
2️⃣ Generating 8 Colors

A loop runs 8 times.

Each iteration:

Generates a random color

Applies it as the background of a color card

Updates the hex code text

3️⃣ Copy to Clipboard

When a user clicks on a hex code:

The value is copied using:

navigator.clipboard.writeText(colorCode);

The user can paste it anywhere.

🚀 How To Run This Project
Option 1: Download ZIP

Download the repository as ZIP.

Extract it.

Open index.html in your browser.

Option 2: Clone Using Git
git clone https://github.com/your-username/color-play-generator.git
cd color-play-generator

Then open:

index.html

in your browser.

🌍 Live Demo (Optional)

If deployed using GitHub Pages:

https://your-username.github.io/color-play-generator/
📖 Usage Guide

Open the application.

Click the Generate Colors button.

8 new random colors will appear.

Click on any hex code to copy it.

Paste the color into your project.
🚀 Mini E-Learning Platform Prototype (VibeLearn)
A simple, single-file e-learning application built as an assignment using the VibeCoding methodology (leveraging AI-assisted development) to demonstrate core front-end skills.


✨ Features
This prototype meets the core requirements of the assignment:

Course Listing: Displays a clean grid of at least three pre-defined courses.

Course Details: Clicking a course opens a modal view showing the description and list of lessons.

Progress Tracking: Users can click a "Mark as Completed" button within the modal.

Visual Feedback: The main course list updates the status badge (from "In Progress" to "Completed") in real-time after a course is finished.

Clean UI: Simple, modern, and responsive styling using pure CSS.

Single-File Build: HTML, CSS, and JavaScript are contained in one file for maximum speed and portability.


🛠️ Technology Stack
This project uses foundational web technologies:

HTML5: Structure and content.

CSS3: Styling and visual effects (including hover effects).

Vanilla JavaScript: Logic for data handling, DOM manipulation, and user interaction.


🏃 How to Run the Prototype
Since this is a single-file prototype, no special setup, build tools, or servers are required.

Save the Code: Copy the entire code block and save it into a text file named index.html on your computer.

Open in Browser: Double-click the index.html file.

The application will launch immediately in your default web browser.


💡 VibeCoding & Prototype Structure
The core of the application logic is in the <script> tag:

Data Source: The course list is stored in a JavaScript array named courses. You can easily modify this array to add, remove, or change course details.

JavaScript

let courses = [
    // ... course objects here
];
Rendering: The renderCourseList() function iterates over the courses array and dynamically injects the HTML for the course cards into the main page container.

Interactions: The showCourseDetails() function handles the display of the modal, and the handleCompleteCourse() function updates the completed: true flag in the JavaScript array and then triggers renderCourseList() to visually update the UI.


📝 Next Steps & Enhancements
For future development, consider extending the prototype with these features:

Local Storage: Save the completed status to the browser's local storage so progress persists after the browser is closed.

Separate Files: Refactor the CSS and JavaScript into separate external files (style.css and script.js) for better organization.

User Authentication (Optional): Add a simple sign-up/login feature using a mock authentication service.
# JavaScript Console Quiz Game

A lightweight, interactive trivia game built with vanilla JavaScript that runs entirely inside the browser console. This project demonstrates core JavaScript fundamentals including arrays, objects, loops, conditionals, functions, string manipulation, and browser dialog methods (`prompt()` and `alert()`).

## Features
- **Structured Question Bank:** Uses an array of objects to store questions and answers cleanly.
- **Case & Whitespace Insensitive:** Processes user input using `.toLowerCase()` and `.trim()` for accurate answer validation.
- **Immediate Feedback:** Alerts the player right after each question whether they were right or wrong, displaying the correct answer if missed.
- **Score Tracking:** Tracks total correct answers and provides a final score summary with a custom performance message.
- **Safe Cancellation:** Gracefully exits if the user clicks "Cancel" on any prompt.

## How to Run the Quiz
1. Open any modern web browser (Chrome, Firefox, Edge, Safari).
2. Open the Developer Tools Console:
   - **Windows/Linux:** Press `Ctrl + Shift + J` (or `F12` and click the **Console** tab).
   - **Mac:** Press `Cmd + Option + J`.
3. Copy the entire code from `quiz.js`.
4. Paste it into the browser console and press **Enter**.
5. Follow the on-screen `prompt()` and `alert()` dialogs to complete the quiz!
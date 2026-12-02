# JavaScript Console Quiz Game

A simple quiz game written in plain JavaScript that runs entirely in the browser console. No HTML or DOM manipulation is used.

## How it works

- Questions and answers are stored in an array called `quizQuestions`. Each item is an object with a `question` and an `answer`.
- The `runQuiz()` function holds all the quiz logic.
- A `for` loop goes through every question and asks it with `prompt()`.
- The answer is cleaned with `toLowerCase()` and `trim()` so capital letters and extra spaces do not matter.
- An `if-else` statement checks the answer. A correct answer adds 1 to `score`.
- `alert()` gives immediate feedback after every question. For a wrong answer, it shows the correct one.
- At the end, an `alert()` shows the final score out of the total number of questions.

## Concepts practised

Arrays, objects, functions, `for` loops, conditionals, string methods, `prompt()` and `alert()`.

## How to run

1. Open any website in your browser (a normal `http`/`https` page works best).
2. Open the developer tools and go to the **Console** tab (press `F12` or `Ctrl + Shift + J`).
3. Copy everything in `quiz.js` and paste it into the console.
4. Press **Enter** to start the quiz.
5. Answer each prompt and read the feedback. Your final score appears at the end.

> If the console blocks pasting, type `allow pasting` and press Enter first.

## Questions in the quiz

| # | Question |
| --- | --- |
| 1 | What is the capital of France? |
| 2 | Which planet is known as the Red Planet? |
| 3 | What is 5 + 7? |
| 4 | Who is President of Russia |
| 5 | Which language is used for web development? |

## Author

Kartikeay Kumar

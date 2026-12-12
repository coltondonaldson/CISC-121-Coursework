# Bubble Sort Sorting Coach

**Colton Donaldson | CISC-121 | Queen's University**

## 🎬 Demo Video

[PASTE VIDEO LINK HERE]

## Project Description

My final project, the Bubble Sort Sorting Coach, is a learning tool that helps teach the user how ascending and descending bubble sort works, one step at a time, through interactive questions and tailored feedback for incorrect answers. The user chooses an ascending or descending sort and a difficulty, gets a random list, and is asked what bubble sort does next. Every wrong answer gets feedback that explains why it is incorrect, so you learn the algorithm by predicting it instead of just watching it.

## Screenshots

*Figure 1: Main application interface.*

[DRAG SCREENSHOT HERE]

*Figure 2: A question with the feedback from the previous answer.*

[DRAG SCREENSHOT HERE]

## Features

- **Ascending and descending bubble sort** as selected by the user
- **Three difficulty levels** with random lists of unique numbers: Easy (4 numbers, 1 to 9), Medium (5 numbers, 1 to 20) and Hard (6 numbers, -20 to 20)
- **Three question types** at each step: which two elements are compared next, whether they should be swapped, and after each pass whether the sort needs another pass or not
- **Specific tailored feedback** for every answer. Wrong answers show the correct answer and the reason why it's correct, such as "3 is greater than 1" or "pass 2 had no swaps" before moving on
- **Dropdowns that only appear when needed** for each question to avoid unnecessary clutter and confusion, with the elements listed in order from smallest to largest
- **Checks for blank answers** and gives a warning if "Start" or "Submit" are pressed without selecting an answer for each of the available dropdowns

## Technologies Used

- Python
- Gradio
- Jupyter Notebook

## Installation and Running the Application

### Prerequisites

- Python 3
- An environment that can run .ipynb files
- The Gradio library

### Step 1: Clone the repository

`git clone https://github.com/coltondonaldson/CISC-121-Coursework`

### Step 2: Install dependencies

`pip install gradio`

### Step 3: Run the application

1. Open `Final Project/Bubble Sort Sorting Coach.ipynb`.
2. Run all cells in order. The last cell launches the app, which will appear at the bottom of the notebook.

### How to Use

1. Select a sort type and a difficulty, then press **Start**.
2. Read the question, pick your answer in the dropdown(s), and press **Submit**.
3. Read the feedback, then answer the next question.
4. Repeat step 3 until the sort is finished. 
5. When the sort is finished, change the settings and press Start to play again.

## Lessons Learned

Through this project I learned how to break a program into separate parts (recorder, question maker, answer checker and interface), keep track of the app's progress with a state list, and show and hide parts of a Gradio interface depending on the current state of the app. 

The biggest challenges were keeping each part of the app working when I changed the inputs of an old function, and figuring out how to use if/elif/else statements to condition the feedback for the user when there were upwards of half a different options for each user input. If I had to go back and retrospectively add variables to a function in a previously completed section, I found it challenging to ensure that I updated all subsequent appearances of the function when it was called upon in later sections. I often got errors when trying to launch the app while I was building it due to not updating the old functions when necessary. 

I tested the app by playing full games on both sorts and every difficulty with a mix of correct, incorrect and blank answers at every step. These tests found an incorrect feedback message and a situation where the app would crash if I pressed submit after completing the sort. 

### Example Test Cases

| Test Case | Expected Result | Initial Result | Final Status |
|---|---|---|---|
| Press Submit without choosing an answer | A message asks for an answer | Successful | Pass |
| Answer the "another pass" question in a descending sort | The next question appears | Successful | Pass |
| Answer "Yes" on a step that should not be swapped | Feedback says the pair should not be swapped, with the reason | Feedback said the pair should be swapped | Fixed |
| Press Submit after the sort is finished | A message says to change the settings and press Start | Not handled before I added a check | Fixed |
| Play a full game on each sort type and difficulty | The sort finishes with a completion message | Successful | Pass |

If I were to start this project again, I would make sure to test that every cell is still running correctly after each and every time I edited an old function. While building this project, there were a few times that I edited an old function, continued working, and then tested later, just to find that nothing is working. This forced me to go back and diagnose where the issue was coming from, which cost me a lot of time in the coding process. If I had just checked to see if everything is still working after each edit, I would know exactly where the error was coming from. 

## Opportunities

In the future, I would like to build on this application by: 
- Add more algorithms, such as selection sort and insertion sort, since the question and checker structure would stay the same, I would just have to add the algorithm and new customized feedback
- Showing the list visually, for example as bars, with the two elements being compared highlighted, instead of only as text
- Add a hint option for Easy mode to assist beginners as they learn the algorithm
- Add an optional scoring mode, such as keeping track of the user's streak of correct answers in a row, or their overall percentage of questions answered correctly
- Adding a "try again" option that lets the user retry a wrong answer before the explanation and the correct answer are shown

## Wins

- Built a working interactive app from scratch with two sort directions and three difficulty levels
- Every wrong answer gets a specific explanation that is adapted to the answer to help the user learn most effectively
- Created an interface that is intuitive and easy to use
- Was able to easily add the descending bubble sort option since the code structure was split into separate parts, so I only had to write a new recorder and add it to the interface

## About the Developer

**Colton Donaldson**

CISC-121 | Queen's University

## Acknowledgements

- Gradio, for the interface library, and the CISC 121 lectures on Gradio (Lecture 15) and bubble sort (Lecture 16)
- Claude (Anthropic), used as a programming assistant. See the AI Use Disclosure below

## AI Use Disclosure

I used Claude (Sonnet 5.5) as a programming assistant throughout this project.

**What I did myself:**
- Came up with the project idea: a sorting coach that quizzes the user on the steps of bubble sort
- Designed how the app works: each question type, no scoring, and the explanations after each wrong answer
- Designed the Easy, Medium and Hard difficulty levels and chose to use random lists of unique numbers
- Decided to add a descending sort function and a sort type selection to the gradio interface
- Wrote the bubble sort step recorders (ascending and descending) using the approach from Lecture 16
- Wrote the feedback messages, the code comments and the notebook descriptions
- Decided how the interface should look and behave, tested the app, and chose what to change
- Set up and managed the GitHub repository and wrote the details of this README

**How AI helped:**
- Helped plan the structure, including splitting the code into a recorder, question maker, answer checker and final interface
- Helped debug errors, such as a copy bug in the recorder, argument mismatches between functions, and an indentation error
- Wrote or fixed code for some parts of the Gradio interface, including how to show or hide dropdowns
- Reviewed and suggested edits to the wording of the feedback the function gives after each answer
- Reviewed my comments and notebook descriptions for accuracy
- Created the outline for the README

**Features used that were not covered in class**:
- Showing and hiding dropdowns, buttons and text boxes as the question changes
- Changing the dropdown choices and clearing the previous selection for each new question asked
- Functions that return an update for several components at once
- The random module, including picking unique numbers for the lists (although I have experience using this module in my undergraduate research)

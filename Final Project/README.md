# Bubble Sort Sorting Coach

## Project Discription

**Demo video:** [PASTE VIDEO LINK HERE]

A learning tool that helps teach the user how ascending and descending bubble sort works, one step at a time, through interactive questions and tailored feedback for incorrect answers. The user chooses an ascending or descending sort and a difficulty, gets a random list, and is asked what bubble sort does next. Every wrong answer gets feedback that explains why it is incorrect, so you learn the algorithm by learning and predicting it instead of just watching it. 

## Features

- **Ascending and descending bubble sort** as selected by the user
- **Three difficulty levels** with random lists of unique numbers: Easy (4 numbers, 1 to 9), Medium (5 numbers, 1 to 20) and Hard (6 numbers, -20 to 20)
- **Three question types** at each step: which two elements are compared next, whether they should be swapped, and after each pass whether the sort needs another pass or not
- **Specific tailored feedback** for every answer. Wrong answers show the correct answer and the reason as to why it's correct, such as "3 is greater than 1" or "pass 2 had no swaps" before moving on
- **Dropdowns that only appear when needed** for each question to avoid unnecessary clutter and confusion, with the elements listed in order from smallest to largest
- **Checks for blank answers** and gives a warning if "Start" or "Submit" are pressed without selected an answer for each of the available dropdowns

## How to Run

1. Install Python and the required library (gradio). 
2. Download or clone this repository.
3. Open `Final Project/Bubble Sort Sorting Coach.ipynb` in Jupyter Notebook.
4. Run all cells in order. The last cell launches the app, which will appear at the bottom of the notebook. 

## How to Use

1. Select a sort type and a difficulty, then press **Start**.
2. Read the question, pick your answer in the dropdown(s), and press **Submit**.
3. Read the feedback, then answer the next question.
4. When the sort is finished, change the settings and press Start to play again.

## Lessons Learned

- Planning the structure first helped. Keeping the recorder, question maker and answer checker separate meant I could fix one without breaking the others.
- Small bugs hide in places I didn't test. Several errors came from a function being changed while another function still used the old inputs.
- I learned to keep the app's state in a list instead of global variables, because global variables were not covered in class.
- Writing feedback for wrong answers took more thinking than the sort itself, since each wrong answer needs a specific reason.

## Opportunities

- The game state is shared by everyone using the app at once. Using Gradio's `gr.State` would give each user their own game
- Add more algorithms, such as selection sort and insertion sort, since the question and checker structure would stay the same
- Add a hint option for Easy mode, show how many swaps each pass had, and add optional scoring
- Deploy the app on Hugging Face so it runs without installing anything

## Wins

- Built a working interactive app from scratch with two sort directions and three difficulty levels
- Every wrong answer gets a specific explanation that is adapted to the answer to help the user learn most effectively
- Created an interface that is intuitive and easy to use
- Was able to easily add the descending bubble sort option since the code structure was split into separate parts, so I only had to write a new recorder and add it to the interface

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

# Bubble Sort Sorting Coach

**Colton Donaldson | CISC-121 | Queen's University**

## 🎬 Demo Video

The demo video for my Bubble Sort Sorting Coach can be found here: https://drive.google.com/file/d/1jirqO-I9gJ5lu-AXAGvZ2jT1cCZaXMdx/view?usp=sharing. 

## Project Description

My final project, the Bubble Sort Sorting Coach, is a learning tool that helps teach the user how ascending and descending bubble sort works, one step at a time, through interactive questions and tailored feedback for incorrect answers. The user chooses an ascending or descending sort and a difficulty, gets a random list, and is asked what bubble sort does next. Every wrong answer gets feedback that explains why it is incorrect, so you learn the algorithm by predicting it instead of just watching it.

## Screenshots

*Figure 1: Start screen, where the user chooses a sort type and difficulty.*
<img width="1019" height="330" alt="image" src="https://github.com/user-attachments/assets/c23e2f64-3717-48c5-8bf8-bfcc7bf0c419" />

*Figure 2: Feedback explaining a wrong answer, followed by the next question.*
<img width="982" height="356" alt="image" src="https://github.com/user-attachments/assets/fc25083b-1dbe-4cd9-803f-68ec1d3fedc5" />

*Figure 3: Feedback after an end-of-pass answer, followed by the first question of the next pass.*
<img width="991" height="450" alt="image" src="https://github.com/user-attachments/assets/f9afe27b-1498-4fbf-a073-40a1cb38eec7" />

*Figure 4: The completed sort.*
<img width="988" height="215" alt="image" src="https://github.com/user-attachments/assets/15be388b-c198-406b-b76f-f8bc2b292ddd" />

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

The biggest challenges were keeping each part of the app working when I changed the inputs of an old function, and figuring out how to use if/elif/else statements to condition the feedback for the user when there were upwards of half a dozen different options for each user input. If I had to go back and retrospectively add variables to a function in a previously completed section, I found it challenging to ensure that I updated all subsequent appearances of the function when it was called upon in later sections. I often got errors when trying to launch the app while I was building it due to not updating the old functions when necessary. 

I tested the app by playing full games on both sorts and every difficulty with a mix of correct, incorrect and blank answers at every step. These tests found an incorrect feedback message and a situation where the app would crash if I pressed submit after completing the sort. 

### Example Test Cases

| Test Case | Expected Result | Initial Result | Final Status |
|---|---|---|---|
| Press Submit without choosing an answer | A message asks for an answer | Successful | Pass |
| Choose two elements that are not neighbours | Feedback explains that bubble sort only compares neighbouring elements | Successful | Pass |
| Answer "Yes" on a step that should not be swapped | Feedback says the pair should not be swapped, with the reason | Feedback said the pair should be swapped | Fixed |
| Press Submit after the sort is finished | A message says to change the settings and press Start | Not handled before I added a check | Fixed |
| Play a full game on each sort type and difficulty | The sort finishes with a completion message | Successful | Pass |

If I were to start this project again, I would make sure to test that every cell is still running correctly after each and every time I edited an old function. While building this project, there were a few times that I edited an old function, continued working, and then tested later, just to find that nothing is working. This forced me to go back and diagnose where the issue was coming from, which cost me a lot of time in the coding process. If I had just checked to see if everything is still working after each edit, I would know exactly where the error was coming from. 

## Opportunities

In the future, I would like to build on this application by: 
- Adding more algorithms, such as selection sort and insertion sort, since the question and checker structure would stay the same and I would only have to add the algorithm and new customized feedback
- Showing the list visually, for example as bars, with the two elements being compared highlighted, instead of only as text
- Adding a hint option for Easy mode to assist beginners as they learn the algorithm
- Adding an optional scoring mode, such as keeping track of the user's streak of correct answers in a row, or their overall percentage of questions answered correctly
- Adding a "try again" option that lets the user retry a wrong answer before the explanation and the correct answer are shown

## Wins

I am particularly proud of being able to provide custom feedback to the user for each common mistake that is made. This is what I feel like truly separates my tool and makes it more of a coach instead of just a simulation. I really enjoyed getting to play with the final product and experiment with each of the different feedback responses while working through each list. 

I am also proud of building an interface that is intuitive and easy to use, and adding different sort types and difficulty levels so that the user can have some variety while using the sorting coach. 

## About the Developer

**Colton Donaldson**

I am a fifth-year student majoring in Mathematics with a double minor in Economics and Statistics. I hope to work in quantitative finance, specifically quant research or portfolio management. Since both require some coding knowledge, I took this course as an elective in my final semester as I thought it might be beneficial for my career. I already have experience in R from my statistics courses, and in Python from my economics courses and my undergraduate research (available on my GitHub), but I have never taken a formal coding class where coding is the primary focus. I have really enjoyed this course and it has strengthened my coding abilities immensely. I hope you enjoy playing around with my final project!

# Bubble Sort Sorting Coach

**Demo video:** [PASTE VIDEO LINK HERE]

A learning tool that quizzes you on how bubble sort works, one step at a time. You choose an ascending or descending sort and a difficulty, get a random list, and are asked what bubble sort does next. Every answer gets feedback that explains why, so you learn the algorithm by predicting it instead of just watching it.

Built for CISC 121 (Fall 2026) at Queen's University using Python and Gradio.

## Features

- **Ascending and descending bubble sort**, chosen by the user
- **Three difficulty levels** with random lists of unique numbers: Easy (4 numbers, 1 to 9), Medium (5 numbers, 1 to 20) and Hard (6 numbers, -20 to 20)
- **Three question types** at each step: which two elements are compared next, whether they should be swapped, and after each pass, whether the sort needs another pass or is finished
- **Explained feedback** for every answer. Wrong answers show the correct answer and the reason, such as "3 is greater than 1" or "pass 2 had no swaps", then the app moves on
- **Dropdowns that show only what is needed** for the current question, and list the elements in order from smallest to largest
- **Checks for blank answers** and a warning if Start is pressed without choosing a sort type and difficulty
- No scoring, since the goal is learning

## How to Run

1. Install Python and the required libraries:
   `pip install gradio jupyter`
2. Download or clone this repository.
3. Open `Final Project/Bubble Sort Sorting Coach.ipynb` in Jupyter.
4. Run all cells in order. The last cell launches the app, which appears in the notebook and at http://127.0.0.1:7860.

## How to Use

1. Select a sort type and a difficulty, then press **Start**.
2. Read the question, pick your answer in the dropdown(s), and press **Submit**.
3. Read the feedback, then answer the next question.
4. When the sort is finished, change the settings and press Start to play again.

## How It Works

The notebook has four parts:

1. **Step Recorder:** runs bubble sort on a copy of the list and saves every comparison
2. **Question Maker:** turns a saved step into question text
3. **Answer Checker:** checks the user's answer against the saved steps and writes the feedback
4. **Gradio Interface:** connects the parts and controls what is shown on screen

The sort is run once at the start of each game and every question is built from the saved steps, so the answers can never disagree with the actual sort.

## Testing

[EDIT TO MATCH WHAT YOU DID, for example:] I played full games on every sort type and difficulty, answering correctly and incorrectly at each stage, and left answers blank to check the warnings. I also checked the recorder's results by hand on small lists. Automated checks of the feedback messages are described in the AI Use section.

## AI Use Disclosure

AI use was permitted for this project by the instructor's course announcement ([DATE]). I used Claude (Anthropic) as a tutor and programming assistant. I can explain all of the code in this project.

**What I did myself:** [EDIT: for example, wrote the bubble sort recorders using the Lecture 16 approach, chose the project idea, difficulty levels and question types, wrote the comments and notebook descriptions, wrote the feedback messages for the first pair and later pairs of a pass, tested the app]

**How AI helped:**
- Explained concepts and helped me plan the structure, including splitting the code into a recorder, question maker, answer checker and interface
- Helped debug errors, such as a copy bug in the recorder, argument mismatches between functions, and an indentation error
- Wrote or fixed code for parts of the Gradio interface, including showing and hiding dropdowns, and the state list that tracks the game
- Helped write the feedback message blocks, for example the end-of-pass explanations, the non-neighbour message and the swap reasons
- Wrote an automated test that played over 1,000 full games and checked every possible answer at every step. It found a bug where a wrong "Yes" on a no-swap step told the user the pair should be swapped, which I fixed
- Reviewed my comments and notebook descriptions for accuracy

**Features used that were not covered in class** (Lecture 15 covers Gradio basics): `gr.update` to show and hide components and change dropdown choices, dropdown choices given as (label, value) pairs, `random.sample` to create lists of unique numbers, and `sorted()` to order the dropdown choices.

## Lessons Learned

[EDIT, IN YOUR OWN WORDS. Starting points based on what happened:]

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

[EDIT, IN YOUR OWN WORDS. For example:]

- Built a working interactive app from scratch with two sort directions and three difficulty levels
- Every answer, right or wrong, gets a correct explanation
- Went from modifying existing code to designing a program from the ground up

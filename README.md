# Guessing-Game
Python project: Guess the number game with limited tries.

Project Objectives
- This project aims to:

        1- Implement a classic number guessing game in Python with a limited number of attempts.

        2- Practice fundamental programming concepts like random number generation, user input, conditional statements, and loops.

        3- Create an interactive, challenge-based experience where the player has three tries to guess the correct number between 1 and 10.

What I Learned

- Developing this game helped me strengthen my understanding of:

        1- Using the random module to generate random numbers.

        2- Taking user input and converting it into an integer.

        3- Handling invalid input using try and except to prevent program crashes.

        4- Applying conditional statements (if, elif, else) to compare values.

        5- Using loops (for) to control the number of attempts.

        6- Working with lists to store and display previous guesses.

        7- Using formatted output (print and f-strings) to improve readability

How It Works

        1- The program imports the random module.

        2- A random number between 1 and 10 is generated and stored as the mystery number.

        3- The user is welcomed and informed that they only have three attempts.

        4- A for loop runs exactly three times to control the number of guesses.

        5- Inside the loop:

                The user is prompted to enter a number.

                try and except are used to handle non-numeric input.

                The program checks whether the number is within the valid range.

                The guess is compared to the mystery number:

                        - If correct, the user wins and the game stops.

                        - If incorrect, the program tells the user whether the guess should be higher or lower.

                        - Each wrong guess is stored in a list and displayed to the user.

        6- If all attempts are used without guessing correctly, the program reveals the correct number and shows all previous guesses.

Efficiency

- The program is efficient and well-suited for a small-scale game.
- It prioritizes clarity, readability, and learning value rather than advanced optimization, which is appropriate for a beginner-level project.

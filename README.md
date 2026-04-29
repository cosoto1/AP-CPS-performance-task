# QUIZ GAME - AP CSP TASK PROJECT

# This list stores all the quiz questions
questions = [
    "What is the capital of France?",
    "Which planet is known as the Red Planet?",
    "What is 5 + 7?",
    "What gas do plants breathe in?"
]

# This list stores the correct answers for each question
answers = [
    "paris",
    "mars",
    "12",
    "carbon dioxide"
]

# Student-developed function (procedure)
# This function asks a question, gets user input,
# checks if it's correct, and returns 1 or 0.
def ask_question(index):
    print("\nQuestion:", questions[index])  # Shows the question
    user_answer = input("Your answer: ").lower()  # Gets user input

    # Selection: checks if the user's answer matches the correct one
    if user_answer == answers[index]:
        print("Correct!")  # Output for correct answer
        return 1           # Returns 1 point
    else:
        print("Incorrect. The correct answer is:", answers[index])  # Output for wrong answer
        return 0           # Returns 0 points


# -----------------------------
# MAIN PROGRAM STARTS HERE
# -----------------------------

print("Welcome to the Quiz Game!")  # Intro message

score = 0  # Keeps track of correct answers

# Iteration: loops through every question in the list
# This means the FIRST thing the user sees after the welcome message
# is Question 1 and a prompt to answer.
for i in range(len(questions)):
    score += ask_question(i)  # Calls the function and adds the returned score

# Final output showing the user's total score
print("\nYou got", score, "out of", len(questions), "correct!")

# Extra feedback based on score
if score == len(questions):
    print("Amazing job!")  # Perfect score
elif score >= 2:
    print("Nice work!")    # Decent score
else:
    print("Keep practicing!")  # Low score

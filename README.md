# Simple Quiz Program

score = 0

print("Welcome to the Quiz!\n")

# Question 1
print("1. Which planet is known as the Red Planet?")
print("a) Earth\nb) Mars\nc) Jupiter")
answer = input("Your answer: ")

if answer.lower() == "b":
    score += 1

# Question 2
print("\n2. Which animal is known as the King of the Jungle?")
print("a) Lion\nb) Tiger\nc) Elephant")
answer = input("Your answer: ")

if answer.lower() == "a":
    score += 1

# Question 3
print("\n3. How many days are there in a week?")
print("a) 5\nb) 7\nc) 10")
answer = input("Your answer: ")

if answer.lower() == "b":
    score += 1

print(f"\nYour final score: {score}/3")# Eshwari-

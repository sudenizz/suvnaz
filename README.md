print("Welcome to my computer quiz game!")

playing = input("Do you want to play? ")
if playing.lower() != "yes":
    print("Maybe next time!")
    quit()

print("Okay! Let's get started :)")
score = 0  # puan sistemi

# 1. soru
questionone = input("What does CPU stand for? ")
if questionone.lower() == "central processing unit":
    print("Correct!")
    score += 1
else:
    print("Incorrect!")

# 2. soru
questiontwo = input("What does GPU stand for? ")
if questiontwo.lower() == "graphics processing unit":
    print("Correct!")
    score += 1
else:
    print("Incorrect!")

# 3. soru
questionthree = input("What does RAM stand for? ")
if questionthree.lower() == "random access memory":
    print("Correct!")
    score += 1
else:
    print("Incorrect!")

# 4. soru
questionfour = input("What does PSU stand for? ")
if questionfour.lower() == "power supply unit":
    print("Correct!")
    score += 1
else:
    print("Incorrect!")

print("You got " + str(score) + " questions correct!")
print("Your score is: " + str((score / 4) * 100) + "%")

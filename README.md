# Simple Guessing Game: Guess the Secret Color

import random

# List of allowed colors (mutable, but defined once here)
ALLOWED_COLORS = ["RED", "BLUE", "GREEN", "YELLOW", "PURPLE", "ORANGE"]

# Pick the secret color randomly from the list
SECRET_COLOR = random.choice(ALLOWED_COLORS) 

# Start the game loop
MAX_GUESSES = 4
guesses_left = MAX_GUESSES
game_won = False

print("--- Guess the Secret Color Game ---")
print(f"Allowed Colors: {', '.join(ALLOWED_COLORS)}")
print(f"You have {MAX_GUESSES} guesses.")

while guesses_left > 0 and not game_won:
    print(f"\nGuesses left: {guesses_left}")
    
    # Get user input
    guess = input("Your guess: ").upper()
    
    # Check if the guess is valid (i.e., in the ALLOWED_COLORS list)
    if guess not in ALLOWED_COLORS:
        print("🛑 That's not a valid color from the list. Try again.")
        continue # Skip the rest of the loop and start over
        
    # Check if the guess is correct
    if guess == SECRET_COLOR:
        print(f"\n🎉 CONGRATULATIONS! You guessed the color {SECRET_COLOR}!")
        game_won = True
    else:
        # Give a simple hint: is the secret color alphabetically before or after?
        if guess < SECRET_COLOR:
            print("❌ Wrong guess. Try a color that comes LATER alphabetically.")
        else:
            print("❌ Wrong guess. Try a color that comes EARLIER alphabetically.")
        
        guesses_left = guesses_left - 1

# Game over message (outside the loop)
if not game_won:
    print(f"\n💔 Game Over! You ran out of guesses.")
    print(f"The secret color was: {SECRET_COLOR}")

print("------------------------------------")

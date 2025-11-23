# CSEPROJECT-
Project 
# Mood-Based Movie & Song Suggestion System
# Introduction to Problem Solving Project

print("=== Mood-Based Movie & Song Recommendation System ===\n")

mood = input("How are you feeling today? ").lower()

print("\n--- Recommendations for you ---")

if mood == "happy":
    print("\nMovies:")
    print("- Zindagi Na Milegi Dobara")
    print("- Yeh Jawaani Hai Deewani")
    print("- 3 Idiots")

    print("\nSongs:")
    print("- Ilahi")
    print("- Gallan Goodiyan")
    print("- Phir Se Ud Chala")

elif mood == "sad":
    print("\nMovies:")
    print("- Tamasha")
    print("- Dear Zindagi")
    print("- Barfi")

    print("\nSongs:")
    print("- Channa Mereya")
    print("- Agar Tum Saath Ho")
    print("- Judaai")

elif mood == "stressed":
    print("\nMovies:")
    print("- The Pursuit of Happyness")
    print("- Life of Pi")
    print("- Wake Up Sid")

    print("\nSongs:")
    print("- Night Changes")
    print("- Kesariya (LoFi)")
    print("- Raabta (Acoustic)")

elif mood == "bored":
    print("\nMovies:")
    print("- Bhool Bhulaiyaa 2")
    print("- Dhol")
    print("- Fukrey")

    print("\nSongs:")
    print("- Nacho Nacho")
    print("- Kala Chashma")
    print("- Coca Cola")

elif mood == "romantic":
    print("\nMovies:")
    print("- Jab We Met")
    print("- Sita Ramam")
    print("- Ae Dil Hai Mushkil")

    print("\nSongs:")
    print("- Raatan Lambiyan")
    print("- Tum Hi Ho")
    print("- Perfect (Ed Sheeran)")

elif mood == "angry":
    print("\nMovies:")
    print("- Warrior")
    print("- Chak De India")
    print("- Bhaag Milkha Bhaag")

    print("\nSongs:")
    print("- Believer")
    print("- Zinda")
    print("- Lose Yourself")

else:
    print("\nSorry, I don't recognize this mood.")
    print("Here are general suggestions:")

    print("\nMovies:")
    print("- The Social Network")
    print("- Taare Zameen Par")
    print("- Dangal")

    print("\nSongs:")
    print("- On My Way")
    print("- Aaj Kal Zindagi")
    print("- Apna Time Aayega")

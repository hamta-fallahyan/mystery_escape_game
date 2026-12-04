ews-zkvc-szu

Reyhaneh Bashiri
6:47 PM
mystery_escape_game

Reyhaneh Bashiri
6:52 PM
def show_intro():
    print("==============================")
    print("     MYSTERY ESCAPE GAME")
    print("==============================")
    print()
    print("You wake up in a locked room.")
    print("You need to find a way to escape.")
    print()


def play_room():
    has_key = False

    while True:
        print()
        print("What do you want to do?")
        print("1. Check the door")
        print("2. Look under the table")
        print("3. Look at the window")

        choice = input("Choose 1, 2, or 3: ")

        if choice == "1":
            if has_key:
                print()
                print("You use the key.")
                print("The door opens!")
                print("You escaped the room!")
                return
            else:
                print()
                print("The door is locked.")

        elif choice == "2":
            if has_key:
                print()
                print("There is nothing else under the table.")
            else:
                print()
                print("You found a small key!")
                has_key = True

        elif choice == "3":
            print()
            print("The window is too high to reach.")

        else:
            print()
            print("Game over!")
            return


def main():
    show_intro()
    play_room()


main()
7:04 PM
.gitignore

Reyhaneh Bashiri
7:07 PM
# Mystery Escape Game

A simple text-based Python game.

In this game, the player wakes up in a locked room.
The player needs to find a key and escape the room.

## How to Run

1. Install Python.
2. Open the project folder in VS Code.
3. Open the terminal.
4. Run this command:

python main.py
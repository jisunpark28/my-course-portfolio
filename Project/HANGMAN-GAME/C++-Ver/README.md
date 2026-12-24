# Word Hint Hangman (C++ Version)

A console Hangman game written in **C++17** and designed with object-oriented programming. The secret words are object-oriented programming terms, such as `ENCAPSULATION` and `ABSTRACTION`. They are loaded from an **Oracle database** through OCCI, and if the database cannot be used, the game falls back to a local `words.txt` file. Each turn shows the word's meaning under the blanks, as a `Hint:` line. During a round, the player can spend energy on two skills: **Letter Hint**, which reveals one hidden letter, and **Energy Heal**, which restores energy.

Part of the [Hangman Game Project](../README.md), where the same game is also built in [Bash](../Bash-Ver), [C](../C-Ver), and [JavaScript](../JavaScript-Ver).

## Highlights

- **Layered structure**: `HangmanApp` (console UI and `OracleWordProvider`), `HangmanCore` (game logic, `FileWordProvider`, skills, player, and renderer), and `HangmanTest` (unit tests). The database code stays in the app layer, so the core logic and the tests do not depend on Oracle.
- **Interface-based word sources**: `IWordProvider` declares `load`, `getRandomWord`, `getHintForWord`, and `wordCount`. `FileWordProvider`, `OracleWordProvider`, and the fake provider in the tests all implement it.
- **Dependency injection**: `HangmanGame` receives an `IWordProvider&` in its constructor, so the game logic does not know where the words come from.
- **Oracle with file fallback**: `main` tries `OracleWordProvider` first. If the config file is missing, the connection fails, or the table is empty, the game uses `FileWordProvider` with `words.txt`. The first line of output says which source was used.
- **Energy instead of lives**: the player starts with 6 energy, shown together with the name and score. Each wrong guess costs 1 energy, and the round ends when the energy reaches 0.
- **Meaning hint on screen**: `HangmanGame::getCurrentHint()` asks the word provider for the meaning of the current answer, and the game prints it as `Hint:` under the `Word:` line on every turn.
- **Polymorphic skills**: `ISkill` is implemented by `LetterHint` (press `1`; costs 2 energy and reveals the leftmost hidden letter) and `EnergyHeal` (press `2`; restores 2 energy, up to a maximum of 6). `PlayerProfile` keeps the skills as `ISkill*` pointers, and each skill reports through `revealsLetter()` whether it reveals a letter.
- **ASCII renderer**: `HangmanRenderer` draws the gallows in stages as energy goes down, a full figure on game over, and a victory pose after a win.
- **Safe resource handling**: dynamically allocated names, words, and skill objects are released in destructors. `HangmanGame`, `FileWordProvider`, and `PlayerProfile` delete their copy constructor and copy assignment to prevent shallow copies.
- **Unit tests**: 11 MSVC CppUnitTest tests, grouped as black-box, white-box, integration, acceptance, and game tests. The game tests inject a `FakeWordProvider`, so no file or database is needed.

## What I learned & applied

- **Abstraction and polymorphism**: I defined interfaces (`IWordProvider`, `ISkill`) with pure virtual functions and let derived classes provide the behavior, calling skills through base-class pointers.
- **Dependency injection**: I passed the word source into `HangmanGame` instead of creating it inside the class. This separated the game logic from the data source and made the logic testable without files or a database.
- **Oracle access from C++ with OCCI**: I created an environment and a connection, ran `SELECT word, hint FROM hangman_words ORDER BY word_id`, read the rows from a `ResultSet`, closed the OCCI resources, and caught `SQLException` so the program can fall back to the file.
- **Configuration outside the code**: the database settings are read from a `key=value` file, `db_config.txt`, which is git-ignored. Only `db_config.example.txt` is committed.
- **File parsing**: `FileWordProvider` counts the non-empty lines first, then allocates one dynamic array of that size. It accepts `WORD:hint`, `WORD|hint`, and word-only lines, and trims spaces and `\r`.
- **Dynamic memory and the Rule of Three**: I managed C-strings and arrays with `new`/`delete` and `new[]`/`delete[]`, and disabled copying for classes that own heap memory.
- **Testing techniques**: I used test doubles (a fake word provider), wrote boundary checks, and organized tests by type (BT, WT, IT, ACPT, GT).
- **Separating projects in Visual Studio**: I split the solution into a static library for the core, a console executable for the app, and a test project.

## Screenshots

The six gameplay screenshots come from one Oracle-connected round, where the secret word is `POINTER`. Each of those screens shows the meaning hint under the word: `A variable that stores the memory address of another variable`.

| Oracle connection at startup | Unit tests: 11 of 11 passed |
| :---: | :---: |
| ![Connected to Oracle, 15 words loaded](docs/oracle-run.png) | ![Test Explorer showing 11 passed](docs/tests-passed.png) |

| Start of a round | During play |
| :---: | :---: |
| ![Oracle connected, empty word, and the meaning hint](images/screenshot-oracle-start.png) | ![Letter T revealed, with the meaning hint](images/screenshot-gameplay.png) |

| After a wrong guess | Letter Hint used |
| :---: | :---: |
| ![Wrong guess Z, energy 4](images/screenshot-wrong-guess.png) | ![Letter Hint revealed the first letter, energy 2](images/screenshot-letter-hint.png) |

| Energy Heal used | Win screen |
| :---: | :---: |
| ![Energy Heal restored energy from 1 to 3](images/screenshot-energy-heal.png) | ![Congratulations and victory pose after the last letter](images/screenshot-win.png) |

## Architecture

```
HangmanApp  (console UI, OracleWordProvider)
   └── HangmanCore  (HangmanGame, FileWordProvider, ISkill + skills, PlayerProfile, HangmanRenderer)
HangmanTest (unit tests against HangmanCore with a FakeWordProvider)
```

## Setup

1. Visual Studio 2022, C++17, **Release x64**.
2. Oracle Instant Client 12.2 (OCCI) for database mode.
3. Copy `HangmanApp/db_config.example.txt` to `HangmanApp/db_config.txt` and fill in your own account. `db_config.txt` is git-ignored.
4. Create the table and insert words in Oracle:
```sql
CREATE TABLE hangman_words (
  word_id NUMBER PRIMARY KEY,
  word    VARCHAR2(30)  NOT NULL UNIQUE,
  hint    VARCHAR2(200) NOT NULL
);
```
5. Build `C++-Ver.sln` and run `HangmanApp` with Ctrl+F5. Without Oracle, the game still runs from `words.txt`.
6. Run the tests from **Test > Test Explorer**.

## How to play

- Enter your name when asked.
- Read the meaning on the `Hint:` line, shown under the word.
- Type a letter and press Enter to guess.
- Type `1` to use **Letter Hint** (Energy -2) or `2` to use **Energy Heal** (Energy +2).
- Guess every letter before the energy reaches 0.

## Files

| File | Role |
| :--- | :--- |
| `HangmanApp/main.cpp` | Chooses the word source, runs the game loop, and prints the meaning hint and skill results |
| `HangmanApp/OracleWordProvider.*` | Reads words and hints from Oracle through OCCI |
| `HangmanApp/words.txt` | Fallback word list |
| `HangmanApp/db_config.example.txt` | Example format for the database settings |
| `HangmanCore/IWordProvider.h` | Word source interface |
| `HangmanCore/FileWordProvider.*` | Reads words and hints from a text file |
| `HangmanCore/HangmanGame.*` | Round state, guesses, skills, and the current meaning hint |
| `HangmanCore/PlayerProfile.*` | Name, score, energy, and skill inventory |
| `HangmanCore/ISkill.h`, `LetterHint.*`, `EnergyHeal.*` | Skill interface and the two skills |
| `HangmanCore/HangmanRenderer.*` | ASCII hangman drawing and victory pose |
| `HangmanTest/` | MSVC unit tests |

## Tech

C++17 · OOP (interfaces, inheritance, polymorphism, composition) · Oracle SQL · OCCI · MSVC CppUnitTest · Visual Studio 2022

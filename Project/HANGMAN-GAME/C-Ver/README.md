# AI Hangman (C Version)

A terminal Hangman game written in **C**. The player types any topic, and the game asks the **Google Gemini API** for one secret word related to that topic, together with a short hint. The program sends an HTTPS POST request with **libcurl**, stores the JSON response in memory that grows as the data arrives, and reads the `WORD|HINT` text from it before the round starts. During play, the topic and the AI hint stay on screen to help the player guess.

Part of the [Hangman Game Project](../README.md), where the same game is also built in [Bash](../Bash-Ver), [JavaScript](../JavaScript-Ver), and [C++](../C++-Ver).

## Highlights

- **Words generated from a topic**: the player enters a topic such as "Harry Potter" or "Marvel Movies", and the AI returns one related word and a short hint in the form `WORD|HINT`.
- **Hint shown during play**: every turn shows the topic, the AI hint, the masked word, the wrong letters, and the remaining lives.
- **Gemini API over HTTPS with libcurl**: the program builds a JSON request body, adds a `Content-Type: application/json` header, and sends a POST request to the Gemini `generateContent` endpoint.
- **API key kept outside the source**: the program reads `GEMINI_API_KEY` from a `.env` file in the current folder. The real key is not written in the C files, and `.env` is ignored by Git.
- **Response buffer that grows as data arrives**: a libcurl write callback uses `realloc` to enlarge the buffer for each chunk of the response and keeps the buffer null-terminated.
- **Simple response parsing**: the program finds the `"text"` field in the JSON with `strstr`, copies its value, and splits that value at `|` into the secret word and the hint. It does not use a JSON library.
- **Missing key or missing text**: if `.env` cannot be read, or the response has no `"text"` field, the program treats the result as an error, shows a message, and returns to the menu.
- **Game rules**: the player has six lives. A letter that was already guessed is rejected, matching ignores upper and lower case, and spaces or hyphens in the word are revealed automatically.
- **Replay on the same topic**: after a round, the player can ask the AI for a new word on the same topic.
- **Menu and screens loaded from files**: the menu offers Start, Instructions, and Exit. The instructions are printed from `instruction.txt`, and the hangman frames are read from `picture.txt`. A win plays a short animation that alternates two frames with `usleep`.

## What I learned & applied

- **Calling a web API from C**: I learned how to create a libcurl easy handle, set options such as `CURLOPT_URL`, `CURLOPT_POSTFIELDS`, and `CURLOPT_WRITEFUNCTION`, check the `CURLcode` result, and free the handle, the header list, and the buffer afterwards.
- **Manual memory management**: I allocated heap memory, grew it with `realloc` while the response arrived, and freed it when the request was done.
- **String processing**: I used `strstr`, `strchr`, `strcpy`, `strlen`, `strcspn`, and `toupper` to parse the response and compare guesses.
- **Splitting a program into modules**: `main.c` runs the menu, `hangman.c` contains the game logic and the network code, and `hangman.h` holds the declarations.
- **Handling input safely**: I cleared leftover characters from `stdin` after `scanf`, and I read the topic with `fgets` so that topics can contain spaces.
- **Keeping secrets out of the code**: I moved the Gemini API key out of `hangman.c` and into `.env`, and I left `.env.example` as the format for that file.

## Screenshots

| Main menu | Instructions |
| :---: | :---: |
| ![Main menu](images/screenshot-menu.png) | ![Instructions](images/screenshot-instructions.png) |

| Typing a topic | Start of a round |
| :---: | :---: |
| ![Typing a topic](images/screenshot-topic.png) | ![Start of a round](images/screenshot-start.png) |

| During play | Win screen |
| :---: | :---: |
| ![Gameplay with topic and AI hint](images/screenshot-gameplay.png) | ![Win screen](images/screenshot-win.png) |

## How to run

On Linux, macOS, or WSL with GCC and the libcurl development headers:

```bash
cd C-Ver
cp .env.example .env
```

Open `.env` and replace `your_gemini_api_key` with your own Gemini API key. Then build and run:

```bash
gcc -o hangman_game main.c hangman.c -lcurl
./hangman_game
```

Run the program from inside `C-Ver`, because it reads `.env`, `instruction.txt`, and `picture.txt` from the current folder. Do not commit `.env`.

## Files

| File | Role |
| :--- | :--- |
| `main.c` | Main menu |
| `hangman.c` | Game logic, `.env` key loading, Gemini API request, and response parsing |
| `hangman.h` | Declarations and includes |
| `.env.example` | Example of the `GEMINI_API_KEY` line to copy into `.env` |
| `instruction.txt` | How-to-play text |
| `picture.txt` | ASCII hangman frames |

## Tech

C · libcurl · Google Gemini API (REST, JSON) · `.env` for the API key · dynamic memory (`malloc`, `realloc`) · file I/O

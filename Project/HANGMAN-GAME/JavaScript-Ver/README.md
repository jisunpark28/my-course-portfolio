# Hangman: Flower Edition (JavaScript Version)

A browser Hangman game built with **HTML, CSS, and vanilla JavaScript**. Instead of a hangman drawing, the game shows a flower. Each wrong guess hides one of six petals. Every word comes with a hint, and the game state is kept private inside a **closure**.

Part of the [Hangman Game Project](../README.md), where the same game is also built in [Bash](../Bash-Ver), [C](../C-Ver), and [C++](../C++-Ver).

## Highlights

- **Flower instead of a gallows**: six petal images are placed around the flower with CSS `rotate()` at 60-degree steps. After each wrong guess, one more petal gets the `petal-hidden` class, fades out, and is hidden.
- **Hints for every word**: 20 web-development words, such as JavaScript, DOM, closure, and regex, are stored with a hint. The hint is shown above the word.
- **Closure-based game state**: `createHangman(secretWord)` keeps `guessedLetters` and `attemptsLeft` private and returns only the methods the page needs: `getDisplayView`, `processGuess`, `isFinished`, `isWin`, `getAttempts`, and `getGuessedLetters`.
- **Array methods instead of manual index loops**: the masked word and the win check use `split`, `map`, `every`, `includes`, and `join`.
- **Input handling**: the text field keeps letters only, and pressing **Enter** submits a guess. A letter that was already guessed is ignored and does not cost an attempt.
- **"Runaway" New Game button**: while a round is still going, hovering over **New Game** moves the button to a random spot on the screen. The button returns to its place when a new game starts.
- **Simple UI**: [MVP.css](https://andybrewer.github.io/mvp/) provides the base styles, and a custom Flexbox layout joins the letter input and the Guess button.

## What I learned & applied

- **Closures for encapsulation**: I kept the game state private inside a function and exposed a small set of methods, similar to what a class does in the C++ version.
- **DOM manipulation and events**: I selected elements with `querySelector` and `querySelectorAll`, updated text, toggled CSS classes, and handled `click`, `input`, `keypress`, `mouseover`, and `load`.
- **Declarative array processing**: I replaced the index-by-index character loops from the Bash and C versions with built-in array methods. I wrote this comparison in a reflection note at the top of `hangman.js`.
- **CSS positioning and transforms**: I placed the petals with absolute positioning inside a relative container, used `transform-origin` as the pivot, and faded a petal with an opacity transition.
- **Dynamic styling from JavaScript**: I switched the New Game button between `relative` and `absolute` positioning and calculated random coordinates inside the window.

## Screenshots

| New game | Letter typed before a guess |
| :---: | :---: |
| ![New game](images/screenshot-start.png) | ![Letter typed in the input](images/screenshot-letter-typed.png) |

| During play | After three wrong guesses |
| :---: | :---: |
| ![Letters revealed during play](images/screenshot-gameplay.png) | ![Three petals hidden](images/screenshot-petals-lost.png) |

| New Game button moved away | Word completed |
| :---: | :---: |
| ![Runaway New Game button](images/screenshot-runaway-button.png) | ![Completed word](images/screenshot-win.png) |

## How to run

Open `hangman.html` in a browser. The page loads MVP.css from a CDN, so an internet connection is needed for the base styling.

Or use the included dev server:

```bash
cd JavaScript-Ver
npm install
npm start
```

## Files

| File | Role |
| :--- | :--- |
| `hangman.html` | Page structure |
| `hangman.css` | Flower layout, petal positions, and input styling |
| `hangman.js` | Word list, closure-based game logic, and event handling |
| `img/background.png` | Flower background |
| `img/petal.png` | Petal image placed six times around the flower |
| `package.json` | `npm start` script for live-server |

## Tech

HTML · CSS (Flexbox, transforms, transitions) · JavaScript (ES6, closures, array methods, DOM events) · MVP.css · live-server

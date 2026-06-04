# Week5_JS_Assignment-IA-assingment-guess-the-number
guess the number game                                                                                                             
[18:17, 6/4/2026] No Calll: const game = {
  numbers: [1, 2, 3, 4, 5],   // ARRAY
  score: {
    wins: 0,
    losses: 0
  }
};

function checkGuess() {
  const userGuess = Number(document.getElementById("guess").value);

  const randomNumber =
    game.numbers[Math.floor(Math.random() * game.numbers.length)];

  let message = "";

  // IF / ELSE logic
  if (userGuess === randomNumber) {
    message = "🎉 Correct! You win!";
    game.score.wins++;
  } else {
    message = ❌ Wrong! The number was ${randomNumber};
    game.score.losses++;
  }

  document.getElementById("result").innerText = message;

  document.getElementById("score").innerText =
    Wins: ${game.score.wins} | Losses: ${game.score.losses};
}
[18:27, 6/4/2026] No Calll: # 🎯 Guess the Number Game

## 📌 About the Game
This is a simple web-based game built using *HTML, CSS, and JavaScript*.  
The player tries to guess a number between *1 and 5*.

---

## 🎮 How to Play
1. Enter a number between 1 and 5
2. Click the *Play* button
3. The computer randomly chooses a number
4. If you guess correctly → You win 🎉
5. If not → You lose ❌
6. Your score is shown on the screen

---

## 🧠 Features
- Uses arrays (numbers list)
- Uses objects (game score tracking)
- Uses if/else logic (win or lose)
- Simple interactive UI

---

## 🖥️ Technologies Used
- HTML
- CSS
- JavaScript

---

## 📸 Screenshot / GIF
(Add your screenshot or GIF here)

Example:

![Game Screenshot](screenshot.png)

OR GIF:

![Gameplay GIF](game.gif)

---

## 🚀 How to Run
1. Download or clone this repo
2. Open index.html in a browser
3. Start playing!

---

## ✨ Author
Your Name

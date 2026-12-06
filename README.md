# 🧠 Quiz Time

A simple multiple-choice quiz game with a soft **glassmorphism** look, built with **pure HTML, CSS, and JavaScript** in a single file.

🎮 **Demo:** https://<username>.github.io/quiz-time/

## ✨ Features
- 10 multiple-choice questions (general knowledge, in Indonesian)
- Instant feedback: the correct answer is highlighted when you get it wrong
- Live score (10 points per correct answer) and progress bar
- Result screen with a trophy and message based on your score
- Retry anytime
- No time limit, responsive on mobile and desktop

## 🚀 Getting Started
```bash
git clone https://github.com/<username>/quiz-time.git
cd quiz-time
```
Open `index.html` in your browser, or use Live Server in VS Code.

## 🏆 Result Levels
| Score | Result |
|---|---|
| 80% and above | 🏆 Hebat Sekali! |
| 50% – 79% | 🥈 Kerja Bagus! |
| Below 50% | 🌱 Jangan Menyerah! |

## ✏️ Customize Questions
Edit the `questions` array in `index.html`:
```js
{
  q: "Your question?",
  options: ["A", "B", "C", "D"],
  answer: 1   // index of the correct option (starts from 0)
}
```

## 📁 Structure
```
quiz-time/
├── index.html   (HTML, CSS, and JS in one file)
└── README.md
```

## 🛠️ Built With
HTML5 • CSS3 (glassmorphism, backdrop-filter) • Vanilla JavaScript • Google Fonts (Plus Jakarta Sans)

## 🗺️ Roadmap
- [ ] Timer per question
- [ ] More categories
- [ ] Saved high score
- [ ] Shuffle questions

## 👤 Author
Made by **<Your Name>** — [GitHub](https://github.com/<username>)

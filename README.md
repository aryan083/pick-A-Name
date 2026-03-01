# 🎲 LuckyDraw — Who Goes First?

A beautiful, single-file HTML app that randomly picks a name from a list. Perfect for deciding who pays the bill, who goes first, who picks the restaurant, and more.

---

## ✨ Features

- **Add & remove names** — type a name and press Enter or click `+` to add; remove any name with the ✕ button
- **Animated roll** — a suspense-building slot-machine effect plays before the winner is revealed
- **Confetti burst** — a celebratory confetti animation fires on every draw
- **Fun occasion text** — randomly assigns a fun context to the winner (e.g. "pays the bill 💸", "picks the restaurant!", "tries it first!")
- **Draw history** — keeps a log of the last 8 draws with timestamps
- **Dark & Light mode** — defaults to dark mode with a one-click ☀️/🌙 toggle
- **Fully responsive** — works great on mobile, tablet, and desktop
- **Zero dependencies** — pure HTML, CSS, and vanilla JavaScript; no frameworks, no installs

---

## 🚀 Getting Started

No installation or build step needed. Just open the file in any modern browser.

```bash
# Option 1: Open directly
open name-picker.html

# Option 2: Serve locally (optional, for any browser compatibility)
npx serve .
# or
python3 -m http.server 8080
```

Then visit `http://localhost:8080/name-picker.html` if serving locally.

---

## 🕹️ How to Use

1. **Add names** — type each participant's name into the input field and press `Enter` or click the `+` button. Names appear as removable pills below the input.
2. **Remove a name** — click the `✕` on any pill to remove that person from the draw.
3. **Draw** — click **🎲 Draw a Name**. Watch the roller spin, then see the winner revealed with confetti!
4. **Draw again** — click the button again for another round. The name list stays intact.
5. **Clear All** — removes all names and resets the app.
6. **History** — scroll down to see a timestamped log of all past draws in the current session.

---

## 🎨 Design

| Detail | Choice |
|---|---|
| Default theme | Dark (`#0d0d10` background) |
| Light theme | Warm off-white (`#f5f4ef`) |
| Display font | [Syne](https://fonts.google.com/specimen/Syne) — bold, geometric |
| Body font | [DM Sans](https://fonts.google.com/specimen/DM+Sans) — clean, readable |
| Accent color | Amber/gold (`#f0c040`) |
| Background texture | Subtle CSS grid overlay |
| Animations | CSS keyframes — pill pop-in, card reveal, name roll, confetti fall |

---

## 📁 File Structure

```
name-picker.html    ← The entire app (HTML + CSS + JS in one file)
README.md           ← This file
```

---

## 🌐 Browser Support

Works in all modern browsers: Chrome, Firefox, Safari, Edge. No polyfills required.

---

## 💡 Use Cases

- **Splitting the bill** — who pays tonight?
- **Food tastings** — who tries the dish first?
- **Games & challenges** — who goes first?
- **Chores & tasks** — who takes out the trash?
- **Presentations** — who presents first?
- **Any group decision** — let fate be the referee!

---

## 📝 License

Free to use and modify. No attribution required.

# 🚀 Coming Soon Landing Page

### A responsive Coming Soon page with a real-time countdown timer!

Coming Soon is a landing page built using HTML, CSS, and JavaScript. It features a countdown timer that displays the remaining time until a launch date, along with an interactive email subscription form that provides feedback after submission.

---

## 🌐Live Demo

(https://rahafjadallah.github.io/Coming-Soon-Countdown/)

---

## 📸 Preview

https://rahafjadallah.github.io/Coming-Soon-Countdown/<img width="1365" height="650" alt="image" src="https://github.com/user-attachments/assets/14f2c9b0-ab27-4fe9-b5f7-c89d98243819" />

---

## ✨ Features

- Real-time countdown timer.
- Displays remaining days, hours, minutes, and seconds.
- Automatically updates every second.
- Customizable launch date and time.
- Email subscription form.
- Loading spinner during form submission.
- Success message after form submission.
- Prevents page reload when submitting the form.
- Responsive and user-friendly design.

---

## 🛠️ Technologies Used

- HTML5
- CSS3
- JavaScript (ES6+)
- DOM Manipulation
- JavaScript Date Object
- setInterval()
- setTimeout()
- Event Handling

---

## ⚙️ How It Works

### Countdown Timer

1. Defines a specific launch date using the JavaScript Date Object.
2. Gets the current date and time.
3. Calculates the difference between the launch date and the current time.
4. Converts the remaining time into days, hours, minutes, and seconds.
5. Updates the countdown display every second.
6. Displays `00:00:00:00` when the countdown reaches zero.

### Email Subscription Form

1. Prevents the default form submission behavior.
2. Displays a loading spinner on the submit button.
3. Disables the button during the simulated submission process.
4. Displays a success message after a short delay.

---

## 📂 Project Structure

```text
Coming-Soon-Countdown/
│
├── index.html
├── style.css
├── index.js
└── README.md
```

---

## 📚 What I Learned

- Working with the JavaScript Date Object.
- Calculating time differences.
- Using `Math.floor()` and the modulo operator `%`.
- Updating the DOM dynamically.
- Formatting numbers using `String.padStart()`.
- Using `setInterval()` for repeated execution.
- Using `setTimeout()` for delayed execution.
- Handling form submission events.
- Preventing default browser behavior using `preventDefault()`.
- Creating loading states and success feedback.
- Disabling buttons during processing.

---

## 🚀 Future Improvements

- [ ] Add real email validation.
- [ ] Connect the subscription form to a backend API.
- [ ] Store email subscriptions in a database.
- [ ] Add animations to countdown numbers.
- [ ] Add a customizable launch date.
- [ ] Improve accessibility.

---

## ▶️ Getting Started

1. Clone the repository:

   ```bash
   git clone https://github.com/your-username/Coming-Soon-Countdown.git
   ```

2. Open the project folder.

3. Run `index.html` in your browser or use the Live Server extension in VS Code.

---

## 👩‍💻 Author

**Rahaf Jadallah**

---

⭐ If you like this project, feel free to star the repository!

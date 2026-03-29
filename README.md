# 🎯 Attendance Goal Tracker

A sleek, modern web application designed to help students navigate the classic 75% attendance rule without the stress of manual math. 

This tool provides a dynamic dashboard that instantly calculates your current attendance percentage and gives you actionable data—telling you exactly how many classes you need to attend to reach the safe zone, or how many you can afford to skip if you are ahead.

## ✨ Features

* **Real-Time Calculation:** Input your total and attended classes to see your percentage instantly.
* **Modern Dashboard UI:** A dark-themed, eye-friendly interface designed for quick readability.
* **Dynamic Circular Progress:** A visual gauge that maps your progress against the 75% goal line.
* **Contextual Action Plans:**
    * 🟢 **Safe Zone:** Tells you exactly how many consecutive upcoming classes you can miss while staying at or above 75%.
    * 🔴 **Danger Zone:** Calculates the exact number of consecutive classes you must attend to climb back to 75%.
* **Zero Dependencies:** Built entirely with vanilla HTML, CSS, and JavaScript. Fast, lightweight, and runs locally.

## 🚀 Live Demo

[**View the Live Tracker Here**](https://yourusername.github.io/attendance-calculator)  
*(Note: Replace the link above with your actual GitHub Pages URL once it is live!)*

## 📸 Screenshot

*(Pro-tip: You can drag and drop the UI screenshot you took directly into this README editor on GitHub, and it will generate an image link for you. Replace this text with that link!)*

## 💻 How to Use Locally

Since this project uses vanilla web technologies, you don't need any complex setup or build tools.

1.  Clone this repository to your local machine:
    ```bash
    git clone [https://github.com/yourusername/attendance-calculator.git](https://github.com/yourusername/attendance-calculator.git)
    ```
2.  Navigate to the project folder.
3.  Open `index.html` directly in any modern web browser.
4.  Enter your class data and let the tracker do the rest!

## 🛠️ The Math Behind It

If you are curious about how the action plans are calculated:

* **To find how many classes you can safely miss:** `Floor((Attended - 0.75 * Total) / 0.75)`
* **To find how many consecutive classes you must attend:** `Ceil((0.75 * Total - Attended) / 0.25)`

## 🤝 Contributing

Feel free to fork this project, submit pull requests, or open issues to suggest new features (like saving data to local storage or tracking multiple subjects at once).

---
**Built to make the semester a little bit easier.**

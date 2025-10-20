<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Advanced Styling and JavaScript - Task 3</title>
  <style>
    /* ====== General Styling ====== */
    body {
      font-family: "Poppins", sans-serif;
      margin: 0;
      padding: 0;
      text-align: center;
      background-color: #f2f7fa;
      color: #333;
    }

    header {
      background-color: #007b83;
      color: white;
      padding: 20px 0;
    }

    h1 {
      margin: 0;
      font-size: 2rem;
    }

    section {
      background: white;
      margin: 30px auto;
      padding: 20px;
      border-radius: 12px;
      box-shadow: 0 4px 10px rgba(0, 0, 0, 0.1);
      width: 90%;
      max-width: 700px;
    }

    h2 {
      color: #007b83;
    }

    /* ====== Responsive Section ====== */
    .responsive-box {
      background-color: #ff7675;
      padding: 20px;
      color: white;
      font-size: 20px;
      border-radius: 10px;
      margin-top: 10px;
    }

    @media (max-width: 768px) {
      .responsive-box {
        background-color: #74b9ff;
        font-size: 18px;
      }
    }

    @media (max-width: 480px) {
      .responsive-box {
        background-color: #55efc4;
        font-size: 16px;
      }
    }

    /* ====== Quiz Section ====== */
    .quiz-container {
      text-align: left;
      margin-top: 10px;
    }

    .question {
      font-weight: bold;
      margin-top: 10px;
    }

    .options label {
      display: block;
      margin: 5px 0;
    }

    .quiz-btn {
      background-color: #007b83;
      color: white;
      border: none;
      padding: 10px 20px;
      border-radius: 6px;
      cursor: pointer;
      margin-top: 15px;
    }

    .quiz-btn:hover {
      background-color: #005f64;
    }

    /* ====== Joke API Section ====== */
    .api-box {
      background-color: #e9f5f5;
      border-radius: 10px;
      padding: 15px;
      margin-top: 10px;
    }

    button {
      background-color: #007b83;
      color: white;
      border: none;
      padding: 10px 20px;
      border-radius: 6px;
      cursor: pointer;
      margin-top: 15px;
    }

    button:hover {
      background-color: #005f64;
    }
  </style>
</head>
<body>

  <!-- Header -->
  <header>
    <h1>Advanced Styling and JavaScript - Task 3</h1>
  </header>

  <!-- Step 1: Responsive Design -->
  <section>
    <h2>1️⃣ Responsive Design Using Media Queries</h2>
    <p>Resize your browser to see background and text changes below 👇</p>
    <div class="responsive-box">
      This box changes color and font size based on your device screen!
    </div>
  </section>

  <!-- Step 2: Interactive Quiz -->
  <section>
    <h2>2️⃣ Interactive Quiz Using JavaScript</h2>
    <div class="quiz-container" id="quiz">
      <div class="question" id="question">Loading question...</div>
      <div class="options" id="options"></div>
      <button class="quiz-btn" onclick="nextQuestion()">Next</button>
      <p id="result"></p>
    </div>
  </section>

  <!-- Step 3: Fetch Data from Joke API -->
  <section>
    <h2>3️⃣ Fetch Data from an API Using JavaScript</h2>
    <div class="api-box">
      <p id="joke">Click the button to get a random joke!</p>
      <button onclick="getJoke()">Get Joke</button>
    </div>
  </section>

  <!-- JavaScript -->
  <script>
    /* ===== Step 2: Quiz Logic ===== */
    const quizData = [
      {
        question: "1. What does CSS stand for?",
        options: ["Creative Style Sheets", "Cascading Style Sheets", "Colorful Style Sheets", "Computer Style Syntax"],
        answer: "Cascading Style Sheets"
      },
      {
        question: "2. Which HTML tag is used to include JavaScript code?",
        options: ["<script>", "<javascript>", "<js>", "<code>"],
        answer: "<script>"
      },
      {
        question: "3. Which symbol is used for comments in CSS?",
        options: ["// comment", "# comment", "/* comment */", "<!-- comment -->"],
        answer: "/* comment */"
      }
    ];

    let currentQuestion = 0;
    let score = 0;

    function loadQuestion() {
      const q = quizData[currentQuestion];
      document.getElementById("question").textContent = q.question;

      const optionsContainer = document.getElementById("options");
      optionsContainer.innerHTML = "";

      q.options.forEach(opt => {
        const label = document.createElement("label");
        label.innerHTML = `<input type="radio" name="option" value="${opt}"> ${opt}`;
        optionsContainer.appendChild(label);
      });
    }

    function nextQuestion() {
      const selected = document.querySelector('input[name="option"]:checked');
      if (!selected) {
        alert("Please select an answer!");
        return;
      }

      if (selected.value === quizData[currentQuestion].answer) score++;

      currentQuestion++;

      if (currentQuestion < quizData.length) {
        loadQuestion();
      } else {
        document.getElementById("quiz").innerHTML =
          `<h3>Your Score: ${score} / ${quizData.length}</h3>`;
      }
    }

    loadQuestion();

    /* ===== Step 3: Fetch Joke API ===== */
    async function getJoke() {
      const res = await fetch("https://official-joke-api.appspot.com/random_joke");
      const data = await res.json();
      document.getElementById("joke").textContent = `${data.setup} — ${data.punchline}`;
    }
  </script>
</body>
</html>
<img width="1919" height="996" alt="Screenshot 2025-10-20 184239" src="https://github.com/user-attachments/assets/d09e4f56-617a-432d-ac02-e4c39afc8221" />
<img width="999" height="344" alt="Screenshot 2025-10-20 184253" src="https://github.com/user-attachments/assets/3a9d9c92-a249-4d4e-9c0b-2396926b9669" />




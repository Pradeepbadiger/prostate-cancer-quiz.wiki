<!DOCTYPE html>
<html>
<head>
  <title>Prostate Cancer Quiz</title>
  <style>
    /* Add your CSS styles here */
    body {
      font-family: Arial, sans-serif;
    }

    .container {
      max-width: 600px;
      margin: 0 auto;
      padding: 20px;
    }

    h1 {
      text-align: center;
    }

    .question {
      margin-bottom: 10px;
      font-weight: bold;
    }

    .options {
      margin-bottom: 10px;
    }

    .btn {
      display: inline-block;
      padding: 8px 16px;
      font-size: 16px;
      text-align: center;
      text-decoration: none;
      background-color: #4CAF50;
      color: #fff;
      border: none;
      cursor: pointer;
    }

    .btn:hover {
      background-color: #45a049;
    }

    .result {
      text-align: center;
      font-weight: bold;
      margin-top: 20px;
    }
  </style>
</head>
<body>
  <div class="container">
    <h1>Prostate Cancer Quiz</h1>
    <div id="quiz-container">
      <div id="question"></div>
      <div id="options"></div>
      <button id="next-btn" class="btn">Next</button>
      <div id="result" class="result"></div>
    </div>
  </div>

  <script>
    // Quiz Questions
    var questions = [
      {
        question: "What is the prostate?",
        options: ["A gland in the male reproductive system", "A type of cancer treatment", "A muscle in the abdomen", "A bone in the leg"],
        answer: 0
      },
      {
        question: "What are the common symptoms of prostate cancer?",
        options: ["Frequent urination", "Blood in urine or semen", "Erectile dysfunction", "All of the above"],
        answer: 3
      },
      {
        question: "Which screening test is commonly used for prostate cancer?",
        options: ["PSA test", "Mammogram", "Colonoscopy", "Pap smear"],
        answer: 0
      },
      {
        question: "At what age should men consider regular prostate cancer screening?",
        options: ["30-40 years old", "40-50 years old", "50-60 years old", "60-70 years old"],
        answer: 2
      }
      // Add more questions here...
    ];

    var currentQuestion = 0;
    var score = 0;

    var questionElement = document.getElementById("question");
    var optionsElement = document.getElementById("options");
    var resultElement = document.getElementById("result");
    var nextButton = document.getElementById("next-btn");

    function showQuestion() {
      var question = questions[currentQuestion];
      questionElement.textContent = question.question;

      optionsElement.innerHTML = "";
      for (var i = 0; i < question.options.length; i++) {
        var option = document.createElement("button");
        option.textContent = question.options[i];
        option.classList.add("btn");
        option.dataset.index = i;
        option.addEventListener("click", selectOption);
        optionsElement.appendChild(option);
      }

      nextButton.style.display = "none";
    }

    function selectOption(event) {
      var selectedOptionIndex = event.target.dataset.index;
      var question = questions[currentQuestion];

      if (selectedOptionIndex == question.answer) {
        score++;
      }

      optionsElement.querySelectorAll(".btn").forEach(function (btn) {
        btn.disabled = true;
      });

      nextButton.style.display = "block";
    }

    function showNextQuestion() {
      currentQuestion++;

      if (currentQuestion < questions.length) {
        showQuestion();
      } else {
        showResult();
      }
    }

    function showResult() {
      var totalQuestions = questions.length;
      var percentage = (score / totalQuestions) * 100;

      resultElement.textContent = "Quiz Complete! Your Score: " + score + "/" + totalQuestions + " (" + percentage + "%)";
    }

    // Start the quiz
    showQuestion();

    // Event Listener for next button
    nextButton.addEventListener("click", showNextQuestion);
  </script>
</body>
</html>

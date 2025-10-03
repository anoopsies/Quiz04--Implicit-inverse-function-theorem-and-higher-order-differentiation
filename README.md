# Quiz04--Implicit-inverse-function-theorem-and-higher-order-differentiation
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Quiz: Implicit, Inverse function theorem and Higher-Order Differentiation(by AnoopSV)</title>
  <script src="https://polyfill.io/v3/polyfill.min.js?features=es6"></script>
  <script id="MathJax-script" async
    src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js"></script>
  <style>
    body { font-family: Arial, sans-serif; margin: 20px; }
    .question { margin-bottom: 20px; }
    button { padding: 10px; background: #007BFF; color: white; border: none; cursor: pointer; border-radius: 5px; }
    button:hover { background: #0056b3; }
    #result { margin-top: 20px; font-weight: bold; }
    .correct { color: green; }
    .incorrect { color: red; }
    .explanation { font-style: italic; color: #444; }
  </style>
</head>
<body>
  <h2>Quiz: Implicit, Inverse, and Higher-Order Differentiation</h2>
  <form id="quizForm">

    <div class="question">
      <p>1. If \(f(x)=\sin x\), then \(\dfrac{d}{dy}\big(f^{-1}(y)\big)\) at \(y=\tfrac{1}{2}\) is:</p>
      <label><input type="radio" name="q1" value="a"> \(\sqrt{3}\)</label><br>
      <label><input type="radio" name="q1" value="b"> \(\dfrac{2}{\sqrt{3}}\)</label><br>
      <label><input type="radio" name="q1" value="c"> \(\dfrac{1}{\sqrt{3}}\)</label><br>
      <label><input type="radio" name="q1" value="d"> Not defined</label>
    </div>

    <div class="question">
      <p>2. If \(x^2+y^2=25\), then \(\dfrac{dy}{dx}\) is:</p>
      <label><input type="radio" name="q2" value="a"> \(-\dfrac{x}{y}\)</label><br>
      <label><input type="radio" name="q2" value="b"> \(\dfrac{x}{y}\)</label><br>
      <label><input type="radio" name="q2" value="c"> \(-\dfrac{y}{x}\)</label><br>
      <label><input type="radio" name="q2" value="d"> \(\dfrac{y}{x}\)</label>
    </div>

    <div class="question">
      <p>3. The 4th derivative of \(f(x)=\sin x\) is:</p>
      <label><input type="radio" name="q3" value="a"> \(\sin x\)</label><br>
      <label><input type="radio" name="q3" value="b"> \(-\cos x\)</label><br>
      <label><input type="radio" name="q3" value="c"> \(\cos x\)</label><br>
      <label><input type="radio" name="q3" value="d"> \(-\sin x\)</label>
    </div>

    <div class="question">
      <p>4. The 6th derivative of \(e^x\) is:</p>
      <label><input type="radio" name="q4" value="a"> \(e^x\)</label><br>
      <label><input type="radio" name="q4" value="b"> 0</label><br>
      <label><input type="radio" name="q4" value="c"> \(6e^x\)</label><br>
      <label><input type="radio" name="q4" value="d"> \(\tfrac{1}{6}e^x\)</label>
    </div>

    <div class="question">
      <p>5. If \(f(x)=x^3\), then the 3rd derivative is:</p>
      <label><input type="radio" name="q5" value="a"> 0</label><br>
      <label><input type="radio" name="q5" value="b"> 6</label><br>
      <label><input type="radio" name="q5" value="c"> 3x</label><br>
      <label><input type="radio" name="q5" value="d"> 2</label>
    </div>

    <div class="question">
      <p>6. If \(y=\ln x\), then the 2nd derivative is:</p>
      <label><input type="radio" name="q6" value="a"> \(\dfrac{1}{x^2}\)</label><br>
      <label><input type="radio" name="q6" value="b"> \(-\dfrac{1}{x^2}\)</label><br>
      <label><input type="radio" name="q6" value="c"> \(\dfrac{1}{x}\)</label><br>
      <label><input type="radio" name="q6" value="d"> \(-\dfrac{1}{x}\)</label>
    </div>

    <div class="question">
      <p>7. If \(f(x)=\tan x\), then \(f''(x)\) is:</p>
      <label><input type="radio" name="q7" value="a"> \(\sec^2 x\)</label><br>
      <label><input type="radio" name="q7" value="b"> \(2\sec^2 x \tan x\)</label><br>
      <label><input type="radio" name="q7" value="c"> \(\sec^4 x\)</label><br>
      <label><input type="radio" name="q7" value="d"> \(\tan^2 x\)</label>
    </div>

    <div class="question">
      <p>8. If \(f(x)=x^5\), then the 5th derivative is:</p>
      <label><input type="radio" name="q8" value="a"> 0</label><br>
      <label><input type="radio" name="q8" value="b"> \(5!\; (=120)\)</label><br>
      <label><input type="radio" name="q8" value="c"> \(5x^4\)</label><br>
      <label><input type="radio" name="q8" value="d"> x</label>
    </div>

    <div class="question">
      <p>9. If \(f(x)=e^{2x}\), then the 3rd derivative is:</p>
      <label><input type="radio" name="q9" value="a"> \(8e^{2x}\)</label><br>
      <label><input type="radio" name="q9" value="b"> \(2e^{2x}\)</label><br>
      <label><input type="radio" name="q9" value="c"> \(6e^{2x}\)</label><br>
      <label><input type="radio" name="q9" value="d"> \(e^{2x}\)</label>
    </div>

    <div class="question">
      <p>10. If \(f(x)=\dfrac{1}{x}\), then \(f''(x)=\):</p>
      <label><input type="radio" name="q10" value="a"> \(\dfrac{1}{x^2}\)</label><br>
      <label><input type="radio" name="q10" value="b"> \(-\dfrac{2}{x^3}\)</label><br>
      <label><input type="radio" name="q10" value="c"> \(-\dfrac{1}{x^2}\)</label><br>
      <label><input type="radio" name="q10" value="d"> \(\dfrac{2}{x^3}\)</label>
    </div>

    <button type="button" onclick="checkAnswers()">Submit</button>
  </form>

  <div id="result"></div>

  <script>
    const correctAnswers = {
      q1: {ans: "b", exp: "If y = f(x) with f(x)=sin x, then (f^{-1})'(y) = 1 / f'(x) where x = f^{-1}(y). For y=1/2, x = arcsin(1/2)=π/6. f'(x)=cos(π/6)=√3/2, so (f^{-1})'(1/2)=1/(√3/2)=2/√3."},
      q2: {ans: "a", exp: "Differentiate: 2x + 2y(dy/dx) = 0 → dy/dx = -x/y."},
      q3: {ans: "a", exp: "Derivatives of sin repeat every 4 steps; the 4th derivative is sin x."},
      q4: {ans: "a", exp: "All derivatives of e^x are e^x, so 6th derivative is e^x."},
      q5: {ans: "b", exp: "f'(x)=3x^2, f''(x)=6x, f'''(x)=6 → third derivative = 6."},
      q6: {ans: "b", exp: "y'=1/x, y'' = -1/x^2."},
      q7: {ans: "b", exp: "f'(x)=sec^2 x, so f''(x)=2 sec^2 x · tan x."},
      q8: {ans: "b", exp: "n-th derivative of x^n is n!, so 5th derivative = 5! = 120."},
      q9: {ans: "a", exp: "f' = 2e^{2x}, f'' = 4e^{2x}, f''' = 8e^{2x}."},
      q10:{ans: "d", exp: "f(x)=x^{-1}; f'=-x^{-2}; f''=2x^{-3} = 2/x^3 (positive)."}
    };

    function checkAnswers() {
      let score = 0;
      let resultHTML = "<h3>Results:</h3>";

      for (let q in correctAnswers) {
        let userAnswer = document.querySelector(`input[name="${q}"]:checked`);
        if (userAnswer) {
          if (userAnswer.value === correctAnswers[q].ans) {
            score++;
            resultHTML += `<p>Question ${q.substring(1)}: <span class="correct">Correct</span> — ${correctAnswers[q].exp}</p>`;
          } else {
            resultHTML += `<p>Question ${q.substring(1)}: <span class="incorrect">Incorrect</span>. Correct answer: <b>${correctAnswers[q].ans.toUpperCase()}</b>. ${correctAnswers[q].exp}</p>`;
          }
        } else {
          resultHTML += `<p>Question ${q.substring(1)}: <span class="incorrect">Not answered</span>. Correct answer: <b>${correctAnswers[q].ans.toUpperCase()}</b>. ${correctAnswers[q].exp}</p>`;
        }
      }

      resultHTML += `<p><strong>Total Score: ${score} / ${Object.keys(correctAnswers).length}</strong></p>`;
      document.getElementById("result").innerHTML = resultHTML;
    }
  </script>
</body>
</html>

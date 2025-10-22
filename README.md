# webs
websi
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>SoulScope – Discover Your Inner Compass</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header>
    <h1>🌈 SoulScope</h1>
    <p>Discover your personality through fun and thoughtful quizzes</p>
    <nav>
      <a href="quiz.html">🎯 Take the Quiz</a>
    </nav>
  </header>
  <main>
    <section>
      <h2>Why SoulScope?</h2>
      <p>We believe self-awareness is the first step to happiness and prosperity. Our quizzes help you reflect, laugh, and grow.</p>
    </section>
  </main>
  <footer>
    <p>Made with ❤️ by Ramandeep & Copilot</p>
  </footer>
</body>
</html>
body {
  font-family: 'Segoe UI', sans-serif;
  background: linear-gradient(to right, #fceabb, #f8b500);
  color: #333;
  margin: 0;
  padding: 0;
}

header {
  background: #ff6f61;
  color: white;
  padding: 30px;
  text-align: center;
  box-shadow: 0 4px 8px rgba(0,0,0,0.2);
}

nav a {
  color: white;
  background: #333;
  padding: 10px 20px;
  border-radius: 5px;
  text-decoration: none;
  margin-top: 10px;
  display: inline-block;
}

main {
  padding: 30px;
  background: #fff8dc;
}

section {
  background: #fff;
  padding: 20px;
  border-radius: 10px;
  box-shadow: 0 2px 6px rgba(0,0,0,0.1);
}

footer {
  text-align: center;
  padding: 15px;
  background: #ffcc70;
  font-weight: bold;
}

form {
  background: #fff;
  padding: 20px;
  border-radius: 10px;
  box-shadow: 0 2px 6px rgba(0,0,0,0.1);
}

button {
  background-color: #4CAF50;
  color: white;
  padding: 10px 20px;
  border: none;
  border-radius: 5px;
  cursor: pointer;
  margin-top: 15px;
}
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Take the Quiz</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header>
    <h1>🧠 Personality Quiz Challenge</h1>
  </header>
  <main>
    <form id="quizForm">
      <h3>1. How do you make decisions?</h3>
      <label><input type="radio" name="q1" value="logic"> Based on logic</label><br>
      <label><input type="radio" name="q1" value="emotion"> Based on emotions</label><br>

      <h3>2. What brings you joy?</h3>
      <label><input type="radio" name="q2" value="growth"> Learning and growth</label><br>
      <label><input type="radio" name="q2" value="connection"> Deep relationships</label><br>

      <h3>3. What do you value most?</h3>
      <label><input type="radio" name="q3" value="freedom"> Freedom and creativity</label><br>
      <label><input type="radio" name="q3" value="stability"> Stability and clarity</label><br>

      <button type="submit">✨ Reveal My Personality</button>
    </form>
    <div id="result" style="margin-top:20px; font-size:1.2em;"></div>
  </main>
  <script src="quiz.js"></script>
</body>
</html>
document.getElementById('quizForm').addEventListener('submit', function(e) {
  e.preventDefault();
  const q1 = document.querySelector('input[name="q1"]:checked');
  const q2 = document.querySelector('input[name="q2"]:checked');
  const q3 = document.querySelector('input[name="q3"]:checked');
  let result = '';

  if (q1 && q2 && q3) {
    if (q1.value === 'logic' && q2.value === 'growth' && q3.value === 'freedom') {
      result = "🧠 You're a Reflective Explorer – curious, independent, and always seeking truth.";
    } else if (q1.value === 'emotion' && q2.value === 'connection' && q3.value === 'stability') {
      result = "💖 You're a Heartful Connector – empathetic, grounded, and deeply relational.";
    } else {
      result = "🌿 You're a Balanced Seeker – blending logic and emotion with a love for harmony.";
    }
    document.getElementById('result').innerText = result;
  } else {
    document.getElementById('result').innerText = "Please answer all questions to see your result.";
  }
});

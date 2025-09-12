<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width,initial-scale=1.0">
  <title>Student Portfolio</title>
  <link rel="stylesheet" href="style.css">
  <script defer src="script.js"></script>

  <!-- EmailJS SDK -->
  <script type="text/javascript" src="https://cdn.emailjs.com/dist/email.min.js"></script>
  <script>
    (function(){
      emailjs.init("YOUR_PUBLIC_KEY"); // replace with your EmailJS Public Key
    })();
  </script>

  <style>
    /* --- Shared Styling for Quiz & Blog --- */
    .quiz-box {
      background: #fff; 
      padding: 20px; 
      border-radius: 10px; 
      box-shadow: 0 4px 10px rgba(0,0,0,0.1); 
      max-width: 400px;
      margin: 20px auto;
    }
    .quiz-box h2 { margin-bottom: 15px; }
    .quiz-box button {
      display: block; 
      width: 100%; 
      margin: 8px 0; 
      padding: 10px; 
      border: none; 
      border-radius: 5px; 
      background: #eee; 
      cursor: pointer;
    }
    .quiz-box button.correct { background: #4caf50; color: #fff; }
    .quiz-box button.wrong { background: #e53935; color: #fff; }

    .blog-container {
      max-width: 800px;
      margin: 20px auto;
      padding: 10px;
    }
    .post {
      background: white;
      padding: 15px;
      margin-bottom: 20px;
      border-radius: 8px;
      box-shadow: 0 0 5px rgba(0,0,0,0.1);
    }
    .post h2 {
      margin: 0 0 10px;
    }
    .post small {
      color: gray;
      font-size: 12px;
    }
  </style>
</head>
<body>

  <!-- Navbar -->
  <header>
    <nav class="navbar">
      <div class="logo">MyPortfolio</div>
      <ul class="nav-links" id="nav-links">
        <li><a href="#home">Home</a></li>
        <li><a href="#about">About</a></li>
        <li><a href="#projects">Projects</a></li>
        <li><a href="#contact">Contact</a></li>
      </ul>
      <div class="menu-toggle" id="menu-toggle">&#9776;</div>
    </nav>
  </header>

  <!-- Hero -->
  <section id="home" class="hero">
    <div class="hero-content">
      <h1>Hello, I'm <span>MR swetha</span></h1>
      <p>I am the student</p>
      <a href="#projects" class="btn">View My Work</a>
    </div>
  </section>

  <!-- About -->
  <section id="about" class="about">
    <h2>About Me</h2>
    <div class="about-content">
      <img src="IMG_20250912_113650.jpg" alt="Profile Photo">
      <p>
        I am a student enthusiastic about technology and design. I love building interactive,
        user-friendly web applications and exploring new tools in the tech world.
      </p>
    </div>
  </section>

  <!-- Projects -->
  <section id="projects" class="projects">
    <h2>My Projects</h2>
    <div class="project-grid">

      <!-- Project 1 -->
      <div class="project-card">
        <h3>Project 1</h3>
        <p>A simple responsive website.</p>
      </div>

      <!-- Project 2: Quiz App -->
      <div class="project-card">
        <h3>Project 2: Quiz App</h3>
        <div class="quiz-box">
          <h2 id="question">Question will appear here</h2>
          <div id="options"></div>
          <p id="result"></p>
        </div>
      </div>

      <!-- Project 3: Blog -->
      <div class="project-card" style="grid-column: span 2;">
        <h3>Project 3: Personal Blog</h3>
        <div class="blog-container" id="postsContainer"></div>
      </div>
    </div>
  </section>

  <!-- Contact -->
  <section id="contact" class="contact">
    <h2>Contact Me</h2>
    <form id="contact-form">
      <input type="text" id="name" name="user_name" placeholder="Your Name" required>
      <input type="email" id="email" name="user_email" placeholder="Your Email" required>
      <textarea id="message" name="message" placeholder="Your Message" required></textarea>
      <button type="submit">Send</button>
    </form>
    <p id="form-status"></p>
  </section>

  <!-- Footer -->
  <footer>
    <p>&copy; 2025 MS priya | All rights reserved</p>
  </footer>

  <!-- Scripts -->
  <script>
    // QUIZ APP
    const questions = [
      {q:"What is the capital of India?", options:["Mumbai","Delhi","Chennai","Kolkata"], answer:"Delhi"},
      {q:"Which is the largest planet?", options:["Earth","Mars","Jupiter","Saturn"], answer:"Jupiter"},
      {q:"Who wrote Ramayana?", options:["Valmiki","Vyasa","Tulsidas","Kalidasa"], answer:"Valmiki"},
      {q:"Which gas do humans breathe in?", options:["Carbon Dioxide","Oxygen","Nitrogen","Helium"], answer:"Oxygen"},
      {q:"What is 5 × 6?", options:["25","30","35","20"], answer:"30"}
    ];
    const randomQuestion = questions[Math.floor(Math.random()*questions.length)];
    document.getElementById("question").textContent = randomQuestion.q;
    const optionsDiv = document.getElementById("options");
    randomQuestion.options.forEach(opt => {
      const btn = document.createElement("button");
      btn.textContent = opt;
      btn.onclick = () => {
        if(opt === randomQuestion.answer){
          btn.classList.add("correct");
          document.getElementById("result").textContent = "✅ Correct!";
        } else {
          btn.classList.add("wrong");
          document.getElementById("result").textContent = "❌ Wrong! Correct answer: " + randomQuestion.answer;
        }
        Array.from(optionsDiv.children).forEach(b => b.disabled = true);
      };
      optionsDiv.appendChild(btn);
    });

    // BLOG APP
    function loadPosts() {
      const postsContainer = document.getElementById("postsContainer");
      const posts = JSON.parse(localStorage.getItem("blogPosts")) || [
        {title: "My First Blog Post", date: new Date(), content: "This is a sample blog post. Add more posts via localStorage!"}
      ];
      postsContainer.innerHTML = "";
      posts.reverse().forEach(post => {
        const postEl = document.createElement("div");
        postEl.classList.add("post");
        postEl.innerHTML = `
          <h2>${post.title}</h2>
          <small>${new Date(post.date).toLocaleString()}</small>
          <p>${post.content}</p>
        `;
        postsContainer.appendChild(postEl);
      });
    }
    loadPosts();
  </script>
</body>
</html>

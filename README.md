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

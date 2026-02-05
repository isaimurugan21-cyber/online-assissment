<!DOCTYPE html>
<html>
<head>
  <title>Online Assessment Platform</title>
  <style>
    body { font-family: Arial; padding: 20px; }
    .hidden { display: none; }
    input, button { margin: 5px 0; }
  </style>
</head>
<body>

<h2>Online Assessment Platform</h2>

<!-- LOGIN -->
<div id="login">
  <h3>Login</h3>
  <input id="username" placeholder="Username"><br>
  <input id="password" type="password" placeholder="Password (admin only)"><br>
  <select id="role">
    <option value="student">Student</option>
    <option value="admin">Admin</option>
  </select><br>
  <button onclick="login()">Login</button>
</div>

<!-- ADMIN -->
<div id="admin" class="hidden">
  <h3>Admin Dashboard</h3>
  <p>Create Question</p>
  <input id="q" placeholder="Question"><br>
  <input id="a" placeholder="Option A"><br>
  <input id="b" placeholder="Option B"><br>
  <input id="c" placeholder="Option C"><br>
  <input id="correct" placeholder="Correct option (a/b/c)"><br>
  <button onclick="saveTest()">Save Test</button>
  <br><br>
  <button onclick="logout()">Logout</button>
</div>

<!-- STUDENT TEST -->
<div id="test" class="hidden">
  <h3>Test</h3>
  <p>Time Left: <span id="time">30</span> seconds</p>
  <p id="question"></p>

  <input type="radio" name="ans" value="a"> <span id="oa"></span><br>
  <input type="radio" name="ans" value="b"> <span id="ob"></span><br>
  <input type="radio" name="ans" value="c"> <span id="oc"></span><br><br>

  <button onclick="submitTest()">Submit</button>
</div>

<!-- RESULT -->
<div id="result" class="hidden">
  <h3>Result</h3>
  <p id="score"></p>
  <button onclick="logout()">Logout</button>
</div>

<script>
let timer;
let timeLeft = 30;
let submitted = false;

// LOGIN
function login() {
  let role = document.getElementById("role").value;
  let user = document.getElementById("username").value;
  let pass = document.getElementById("password").value;

  if (role === "admin") {
    if (user !== "admin" || pass !== "admin123") {
      alert("Invalid admin login");
      return;
    }
    show("admin");
  } else {
    if (user === "") {
      alert("Enter name");
      return;
    }
    loadTest();
    show("test");
    startTimer();
  }
}

// SAVE TEST (ADMIN)
function saveTest() {
  localStorage.setItem("question", q.value);
  localStorage.setItem("a", a.value);
  localStorage.setItem("b", b.value);
  localStorage.setItem("c", c.value);
  localStorage.setItem("correct", correct.value);
  alert("Test saved");
}

// LOAD TEST (STUDENT)
function loadTest() {
  question.innerText = localStorage.getItem("question");
  oa.innerText = localStorage.getItem("a");
  ob.innerText = localStorage.getItem("b");
  oc.innerText = localStorage.getItem("c");
}

// TIMER
function startTimer() {
  timer = setInterval(() => {
    timeLeft--;
    time.innerText = timeLeft;
    if (timeLeft === 0) submitTest();
  }, 1000);
}

// SUBMIT
function submitTest() {
  if (submitted) return;
  submitted = true;
  clearInterval(timer);

  let selected = document.querySelector('input[name="ans"]:checked');
  let score = 0;
  if (selected && selected.value === localStorage.getItem("correct")) {
    score = 1;
  }

  show("result");
  document.getElementById("score").innerText =
    "Your Score: " + score + " / 1";
}

// LOGOUT
function logout() {
  location.reload();
}

// SHOW SECTIONS
function show(id) {
  ["login","admin","test","result"].forEach(x =>
    document.getElementById(x).classList.add("hidden")
  );
  document.getElementById(id).classList.remove("hidden");
}
</script>

</body>
</html>



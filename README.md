# web-development2
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Advanced Web Project</title>

<style>
/* GOOGLE FONT STYLE */
body {
    font-family: 'Segoe UI', sans-serif;
    margin: 0;
    background: linear-gradient(to right, #0f2027, #203a43, #2c5364);
    color: white;
}

/* NAVBAR */
nav {
    display: flex;
    justify-content: space-between;
    padding: 20px;
    background: rgba(0,0,0,0.5);
    position: sticky;
    top: 0;
}

nav a {
    color: white;
    margin: 0 10px;
    text-decoration: none;
}

/* CONTAINER */
.container {
    display: flex;
    flex-wrap: wrap;
    padding: 20px;
}

/* CARD DESIGN */
.section {
    background: rgba(255,255,255,0.1);
    backdrop-filter: blur(10px);
    padding: 20px;
    margin: 10px;
    flex: 1 1 300px;
    border-radius: 15px;
    transition: 0.3s;
}

/* HOVER ANIMATION */
.section:hover {
    transform: scale(1.05);
}

/* INPUTS */
input, textarea, button {
    width: 100%;
    padding: 10px;
    margin: 8px 0;
    border-radius: 8px;
    border: none;
}

button {
    background: #00c6ff;
    color: black;
    cursor: pointer;
    font-weight: bold;
}

/* TODO */
li {
    background: rgba(255,255,255,0.2);
    margin: 5px 0;
    padding: 10px;
    display: flex;
    justify-content: space-between;
    border-radius: 8px;
}

/* GALLERY GRID */
.gallery {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(120px, 1fr));
    gap: 10px;
}

.gallery img {
    width: 100%;
    border-radius: 10px;
    transition: 0.3s;
}

.gallery img:hover {
    transform: scale(1.1);
}

/* FADE ANIMATION */
.fade {
    animation: fadeIn 1s ease-in;
}

@keyframes fadeIn {
    from {opacity: 0;}
    to {opacity: 1;}
}
</style>
</head>

<body>

<nav>
    <h2>🚀 My Portfolio Project</h2>
    <div>
        <a href="#form">Form</a>
        <a href="#todo">To-Do</a>
        <a href="#gallery">Gallery</a>
    </div>
</nav>

<div class="container fade">

<!-- FORM -->
<div class="section" id="form">
    <h2>📩 Contact Form</h2>
    <form onsubmit="return validateForm()">
        <input type="text" id="name" placeholder="Your Name">
        <input type="email" id="email" placeholder="Your Email">
        <textarea id="message" placeholder="Your Message"></textarea>
        <button type="submit">Submit</button>
    </form>
    <p id="msg"></p>
</div>

<!-- TODO -->
<div class="section" id="todo">
    <h2>📝 To-Do List</h2>
    <input type="text" id="task">
    <button onclick="addTask()">Add Task</button>
    <ul id="list"></ul>
</div>

<!-- GALLERY -->
<div class="section" id="gallery">
    <h2>🖼 Image Gallery</h2>
    <input type="text" id="img">
    <button onclick="addImage()">Add Image</button>
    <div class="gallery" id="box"></div>
</div>

</div>

<script>
// FORM VALIDATION
function validateForm() {
    let name = document.getElementById("name").value;
    let email = document.getElementById("email").value;
    let msg = document.getElementById("msg");

    if(name=="" || email==""){
        msg.innerHTML="⚠ Fill all fields";
        msg.style.color="red";
        return false;
    }

    if(!email.includes("@")){
        msg.innerHTML="⚠ Invalid Email";
        msg.style.color="red";
        return false;
    }

    msg.innerHTML="✅ Submitted Successfully";
    msg.style.color="lightgreen";
    return false;
}

// TODO
function addTask(){
    let task = document.getElementById("task").value;
    let list = document.getElementById("list");

    if(task=="") return;

    let li = document.createElement("li");
    li.innerHTML = task + "<button onclick='this.parentElement.remove()'>❌</button>";

    list.appendChild(li);
}

// GALLERY
function addImage(){
    let url = document.getElementById("img").value;
    let box = document.getElementById("box");

    if(url=="") return;

    let img = document.createElement("img");
    img.src = url;

    box.appendChild(img);
}
</script>

</body>
</html>

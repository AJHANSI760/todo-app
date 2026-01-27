# To-Do List App

A simple To-Do List application built using HTML, CSS, and JavaScript.

## Features
- Add tasks
- Delete tasks
- Mark tasks as completed

## Technologies Used
- HTML
- CSS
- JavaScript

## How to Run
Open index.html in a browser.

##CODE

## 1 . index.html 

<!DOCTYPE html>
<html>
<head>
    <title>To-Do List App</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <div class="container">
        <h2>To-Do List</h2>
        <input type="text" id="taskInput" placeholder="Enter a task">
        <button onclick="addTask()">Add</button>
        <ul id="taskList"></ul>
    </div>

    <script src="script.js"></script>
</body>
</html>

## 2. style.css

body {
    font-family: Arial;
    background: #f4f4f4;
    display: flex;
    justify-content: center;
    margin-top: 50px;
}

.container {
    background: white;
    padding: 20px;
    width: 300px;
    border-radius: 8px;
    box-shadow: 0 0 10px gray;
}

input {
    width: 70%;
    padding: 8px;
}

button {
    padding: 8px;
    cursor: pointer;
}

li {
    margin-top: 8px;
    list-style: none;
    background: #e3e3e3;
    padding: 6px;
    display: flex;
    justify-content: space-between;
}

## 3.script.js

function addTask() {
    let input = document.getElementById("taskInput");
    let task = input.value;

    if (task === "") {
        alert("Enter a task");
        return;
    }

    let li = document.createElement("li");
    li.innerHTML = task + 
    " <button onclick='this.parentElement.remove()'>Delete</button>";

    document.getElementById("taskList").appendChild(li);
    input.value = "";
}


[index - Copy.html](https://github.com/user-attachments/files/29074877/index.-.Copy.html)
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Personal Planner</title>

<style>

/* BACKGROUND IMAGE */
body{
    margin:0;
    font-family:"Segoe UI", sans-serif;
    background:url("https://images.unsplash.com/photo-1501339847302-ac426a4a7cbb?auto=format&fit=crop&w=1500&q=80");
    background-size:cover;
    background-position:center;
    height:100vh;
    overflow:hidden;
}

/* DARK OVERLAY */
.overlay{
    position:absolute;
    width:100%;
    height:100%;
    background:rgba(15, 23, 42, 0.65);
    backdrop-filter: blur(6px);
}

/* HEADER */
header{
    position:relative;
    z-index:2;
    text-align:center;
    color:white;
    padding:15px;
    font-size:18px;
    font-weight:600;
}

/* MAIN LAYOUT */
.container{
    position:relative;
    z-index:2;
    display:flex;
    height:90vh;
}

/* CALENDAR */
#calendar{
    width:30%;
    padding:15px;
    overflow:auto;
}

.day{
    padding:12px;
    margin:8px 0;
    border-radius:12px;
    background:rgba(255,255,255,0.08);
    color:white;
    cursor:pointer;
    transition:0.3s;
    border:1px solid rgba(255,255,255,0.1);
}

.day:hover{
    background:rgba(255,255,255,0.15);
}

.today{
    background:rgba(59,130,246,0.7);
    font-weight:bold;
}

/* MAIN PANEL */
#main{
    width:70%;
    padding:20px;
    display:none;
}

/* HEADER DATE */
#dateTitle{
    color:white;
    font-size:20px;
    margin-bottom:10px;
}

/* INPUT BOX */
.inputBox{
    display:flex;
    gap:10px;
    margin-bottom:15px;
}

input, select{
    padding:10px;
    border-radius:10px;
    border:none;
    outline:none;
    background:rgba(255,255,255,0.15);
    color:white;
}

input::placeholder{
    color:#ddd;
}

button{
    padding:10px 15px;
    border:none;
    border-radius:10px;
    background:#22c55e;
    color:white;
    cursor:pointer;
    font-weight:bold;
}

/* BOARD */
.board{
    display:flex;
    gap:12px;
}

.col{
    flex:1;
    background:rgba(255,255,255,0.08);
    border-radius:16px;
    padding:10px;
    min-height:350px;
    border:1px solid rgba(255,255,255,0.1);
    backdrop-filter: blur(10px);
}

.col h3{
    text-align:center;
    color:white;
    margin-bottom:10px;
    letter-spacing:1px;
}

/* TASK CARD */
.task{
    background:rgba(255,255,255,0.15);
    margin:8px 0;
    padding:10px;
    border-radius:10px;
    cursor:pointer;
    color:white;
    transition:0.2s;
}

.task:hover{
    transform:scale(1.03);
    background:rgba(255,255,255,0.25);
}

/* COLORS */
#do h3{color:#fbbf24;}
#doing h3{color:#38bdf8;}
#done h3{color:#34d399;}
#not h3{color:#fb7185;}

</style>
</head>

<body>

<div class="overlay"></div>

<header>
🌿 My Personal Modern Planner
</header>

<div class="container">

<!-- CALENDAR -->
<div id="calendar"></div>

<!-- MAIN -->
<div id="main">

    <div id="dateTitle"></div>

    <div class="inputBox">
        <input id="taskText" placeholder="Write your task...">

        <select id="status">
            <option value="do">DO</option>
            <option value="doing">DOING</option>
            <option value="done">DONE</option>
            <option value="not">NOT</option>
        </select>

        <button onclick="addTask()">Add</button>
    </div>

    <div class="board">

        <div class="col" id="do"><h3>DO</h3></div>
        <div class="col" id="doing"><h3>DOING</h3></div>
        <div class="col" id="done"><h3>DONE</h3></div>
        <div class="col" id="not"><h3>NOT</h3></div>

    </div>

</div>

</div>

<script>

let selectedDate = null;

let data = JSON.parse(localStorage.getItem("modernPlanner")) || {};

function createCalendar(){
    let cal = document.getElementById("calendar");
    let today = new Date();

    for(let i=0;i<35;i++){
        let d = new Date();
        d.setDate(today.getDate()+i);

        let div = document.createElement("div");
        div.className = "day";
        div.innerText = d.toDateString();

        if(d.toDateString() === today.toDateString()){
            div.classList.add("today");
        }

        div.onclick = ()=>openDay(d.toDateString());

        cal.appendChild(div);
    }
}

function openDay(date){
    selectedDate = date;

    document.getElementById("main").style.display = "block";
    document.getElementById("dateTitle").innerText = "📅 " + date;

    if(!data[date]){
        data[date] = {do:[],doing:[],done:[],not:[]};
    }

    render();
}

function addTask(){
    let text = document.getElementById("taskText").value;
    let status = document.getElementById("status").value;

    if(!text || !selectedDate) return;

    data[selectedDate][status].push(text);

    document.getElementById("taskText").value = "";

    render();
}

function moveTask(col,index){
    let task = data[selectedDate][col].splice(index,1)[0];

    let order = ["do","doing","done","not"];
    let next = order[(order.indexOf(col)+1)%4];

    data[selectedDate][next].push(task);

    render();
}

function render(){

    ["do","doing","done","not"].forEach(col=>{
        let box = document.getElementById(col);
        box.innerHTML = `<h3>${col.toUpperCase()}</h3>`;

        data[selectedDate][col].forEach((task,i)=>{
            let div = document.createElement("div");
            div.className = "task";
            div.innerText = task;

            div.onclick = ()=>moveTask(col,i);

            box.appendChild(div);
        });
    });

    localStorage.setItem("modernPlanner", JSON.stringify(data));
}

createCalendar();

</script>

</body>
</html>

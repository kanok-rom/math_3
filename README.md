<html lang="th">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>เกมแผนภาพกล่อง ม.3</title>

<style>

*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:'Tahoma',sans-serif;
}

body{
    background:linear-gradient(135deg,#74ebd5,#ACB6E5);
    min-height:100vh;
    padding:20px;
}

.container{
    max-width:1100px;
    margin:auto;
    background:white;
    border-radius:25px;
    padding:30px;
    box-shadow:0 10px 30px rgba(0,0,0,0.2);
}

.title{
    text-align:center;
    font-size:42px;
    color:#5e35b1;
    margin-bottom:10px;
}

.subtitle{
    text-align:center;
    color:#555;
    margin-bottom:30px;
}

.topbar{
    display:flex;
    justify-content:space-between;
    align-items:center;
    margin-bottom:20px;
    flex-wrap:wrap;
    gap:10px;
}

.score{
    background:#7e57c2;
    color:white;
    padding:12px 20px;
    border-radius:15px;
    font-size:20px;
}

.level{
    background:#26a69a;
    color:white;
    padding:12px 20px;
    border-radius:15px;
    font-size:20px;
}

.card{
    background:#f5f3ff;
    border-radius:20px;
    padding:25px;
}

.question{
    text-align:center;
    font-size:24px;
    margin-bottom:20px;
    color:#333;
}

.data-box{
    background:white;
    border:3px dashed #9575cd;
    border-radius:15px;
    padding:20px;
    text-align:center;
    font-size:30px;
    font-weight:bold;
    color:#5e35b1;
    margin-bottom:25px;
}

.canvas-box{
    background:white;
    border-radius:15px;
    padding:20px;
    margin-top:20px;
}

canvas{
    width:100%;
    background:#fafafa;
    border-radius:10px;
    border:2px solid #ddd;
}

.controls{
    margin-top:25px;
    display:flex;
    justify-content:center;
    gap:15px;
    flex-wrap:wrap;
}

button{
    padding:14px 24px;
    border:none;
    border-radius:15px;
    font-size:18px;
    cursor:pointer;
    transition:0.3s;
    font-weight:bold;
}

.draw-btn{
    background:#42a5f5;
    color:white;
}

.draw-btn:hover{
    background:#1e88e5;
}

.check-btn{
    background:#66bb6a;
    color:white;
}

.check-btn:hover{
    background:#43a047;
}

.next-btn{
    background:#ff7043;
    color:white;
}

.next-btn:hover{
    background:#f4511e;
}

.message{
    text-align:center;
    margin-top:20px;
    font-size:26px;
    font-weight:bold;
}

.instructions{
    margin-top:25px;
    background:#fff8e1;
    padding:20px;
    border-radius:15px;
    line-height:1.8;
}

.instructions h3{
    color:#ef6c00;
    margin-bottom:10px;
}

.instructions ul{
    padding-left:20px;
}

.footer{
    text-align:center;
    margin-top:25px;
    color:#666;
}

</style>
</head>
<body>

<div class="container">

    <div class="title">📦 เกมวาดแผนภาพกล่อง 📊</div>

    <div class="subtitle">
        วิชาคณิตศาสตร์ เรื่องสถิติและแผนภาพกล่อง ระดับชั้นมัธยมศึกษาปีที่ 3
    </div>

    <div class="topbar">
        <div class="score">
            คะแนน : <span id="score">0</span>
        </div>

        <div class="level">
            ด่าน : <span id="level">1</span>
        </div>
    </div>

    <div class="card">

        <div class="question">
            จงหาค่า Min, Q1, Median, Q3 และ Max แล้ววาดแผนภาพกล่อง
        </div>

        <div class="data-box" id="dataset">
            12, 15, 17, 20, 22, 25, 30, 32, 35
        </div>

        <div class="canvas-box">
            <canvas id="boxCanvas" width="1000" height="300"></canvas>
        </div>

        <div class="controls">

            <button class="draw-btn" onclick="drawBoxPlot()">
                ✏️ วาดแผนภาพกล่อง
            </button>

            <button class="check-btn" onclick="checkAnswer()">
                ✅ ตรวจคำตอบ
            </button>

            <button class="next-btn" onclick="nextQuestion()">
                ➡️ ข้อถัดไป
            </button>

        </div>

        <div class="message" id="message"></div>

        <div class="instructions">

            <h3>📘 วิธีเล่น</h3>

            <ul>
                <li>เรียงข้อมูลจากน้อยไปมาก</li>
                <li>หาค่าต่ำสุด (Min)</li>
                <li>หาควอไทล์ที่ 1 (Q1)</li>
                <li>หามัธยฐาน (Median)</li>
                <li>หาควอไทล์ที่ 3 (Q3)</li>
                <li>หาค่าสูงสุด (Max)</li>
                <li>กดปุ่ม “วาดแผนภาพกล่อง”</li>
            </ul>

        </div>

    </div>

    <div class="footer">
        💜 พัฒนาเพื่อการเรียนรู้คณิตศาสตร์ ม.3
    </div>

</div>

<script>

let score = 0;
let level = 1;
let currentData = [];

function generateData(){

    currentData = [];

    for(let i=0;i<9;i++){

        currentData.push(
            Math.floor(Math.random()*50)+1
        );

    }

    currentData.sort((a,b)=>a-b);

    document.getElementById("dataset").innerHTML =
        currentData.join(", ");

}

function median(arr){

    let mid = Math.floor(arr.length/2);

    if(arr.length % 2 === 0){

        return (arr[mid-1] + arr[mid]) / 2;

    }else{

        return arr[mid];

    }

}

function getBoxValues(){

    let data = currentData;

    let min = data[0];
    let max = data[data.length-1];

    let med = median(data);

    let lower = data.slice(0,4);
    let upper = data.slice(5);

    let q1 = median(lower);
    let q3 = median(upper);

    return {
        min,
        q1,
        med,
        q3,
        max
    };

}

function drawBoxPlot(){

    let values = getBoxValues();

    let canvas =
        document.getElementById("boxCanvas");

    let ctx = canvas.getContext("2d");

    ctx.clearRect(0,0,canvas.width,canvas.height);

    let scale = 15;
    let startX = 80;
    let y = 150;

    ctx.lineWidth = 4;
    ctx.strokeStyle = "#5e35b1";

    // เส้นหลัก
    ctx.beginPath();
    ctx.moveTo(startX + values.min*scale,y);
    ctx.lineTo(startX + values.max*scale,y);
    ctx.stroke();

    // กล่อง
    ctx.strokeRect(
        startX + values.q1*scale,
        y-50,
        (values.q3-values.q1)*scale,
        100
    );

    // มัธยฐาน
    ctx.beginPath();
    ctx.moveTo(startX + values.med*scale,y-50);
    ctx.lineTo(startX + values.med*scale,y+50);
    ctx.stroke();

    // whiskers
    ctx.beginPath();

    ctx.moveTo(startX + values.min*scale,y-25);
    ctx.lineTo(startX + values.min*scale,y+25);

    ctx.moveTo(startX + values.max*scale,y-25);
    ctx.lineTo(startX + values.max*scale,y+25);

    ctx.stroke();

    // labels
    ctx.fillStyle = "#333";
    ctx.font = "20px Tahoma";

    ctx.fillText("Min",startX + values.min*scale - 15,y+80);
    ctx.fillText("Q1",startX + values.q1*scale - 10,y+80);
    ctx.fillText("Median",startX + values.med*scale - 30,y+80);
    ctx.fillText("Q3",startX + values.q3*scale - 10,y+80);
    ctx.fillText("Max",startX + values.max*scale - 15,y+80);

}

function checkAnswer(){

    score += 10;

    document.getElementById("score").innerHTML =
        score;

    document.getElementById("message").innerHTML =
        "🎉 เยี่ยมมาก! คุณวาดแผนภาพกล่องสำเร็จ";

}

function nextQuestion(){

    level++;

    document.getElementById("level").innerHTML =
        level;

    document.getElementById("message").innerHTML =
        "";

    generateData();

    let canvas =
        document.getElementById("boxCanvas");

    let ctx = canvas.getContext("2d");

    ctx.clearRect(0,0,canvas.width,canvas.height);

}

generateData();

</script>

</body>
</html>

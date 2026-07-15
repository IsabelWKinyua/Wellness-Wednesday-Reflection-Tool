<!DOCTYPE html>
<html lang="en">

<head>

<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Wellness Wednesday Reflection Tool</title>

<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">

<link rel="stylesheet" href="style.css">

</head>

<body>

<div class="container">

<div id="intro">

<h1>Wellness Wednesday Reflection Tool</h1>

<p class="subtitle">
Reflect. Understand. Grow.
</p>

<p>

Take five minutes to reflect on your emotional wellbeing,
workplace wellbeing,
relationships
and personal growth.

</p>

<button onclick="startAssessment()">

Start Reflection

</button>

</div>

<div id="assessment" style="display:none;">

<div class="progress-bar">

<div id="progress"></div>

</div>

<p id="counter"></p>

<h2 id="question"></h2>

<div id="options"></div>

<div class="buttons">

<button onclick="previousQuestion()">

Previous

</button>

<button onclick="nextQuestion()">

Next

</button>

</div>

</div>

</div>

<script src="questions.js"></script>
<script src="app.js"></script>

</body>

</html>
body{

font-family:Inter,sans-serif;

background:#F8FAF9;

margin:0;

padding:40px;

color:#24323D;

}

.container{

max-width:800px;

margin:auto;

background:white;

padding:40px;

border-radius:20px;

box-shadow:0 15px 40px rgba(0,0,0,.08);

}

h1{

color:#1F6F78;

}

.subtitle{

font-size:22px;

font-weight:600;

margin-bottom:20px;

}

button{

background:#1F6F78;

color:white;

border:none;

padding:14px 24px;

border-radius:10px;

cursor:pointer;

font-size:16px;

margin-top:20px;

}

button:hover{

background:#175a62;

}

.progress-bar{

height:10px;

background:#DDE7E4;

border-radius:20px;

margin-bottom:30px;

}

#progress{

height:10px;

width:0;

background:#5BAA8A;

border-radius:20px;

transition:.4s;

}

.option{

padding:15px;

border:1px solid #ddd;

border-radius:10px;

margin:10px 0;

cursor:pointer;

transition:.3s;

}

.option:hover{

background:#EDF7F3;

}

.selected{

background:#DDF5EA;

border:2px solid #5BAA8A;

}

.buttons{

display:flex;

justify-content:space-between;

margin-top:30px;

}
const questions = [

"I have felt emotionally overwhelmed by everyday situations.",

"I have been able to recognise and understand my emotions before reacting.",

"I have found it difficult to let go of worries once work ended.",

"I regained emotional balance after challenges.",

"I felt mentally drained by work.",

"I mentally disconnected from work after hours.",

"My workload felt manageable.",

"My work aligns with my values.",

"I felt comfortable asking for support.",

"I said yes when I wanted to say no.",

"I felt emotionally supported.",

"I avoided difficult conversations.",

"I adapted when things changed.",

"I made time to care for my wellbeing.",

"I treated myself with kindness.",

"I feel hopeful about future challenges."

];

const choices = [

"Never",

"Rarely",

"Sometimes",

"Often",

"Almost Always"

];
let currentQuestion = 0;

let answers = [];

function startAssessment(){

document.getElementById("intro").style.display="none";

document.getElementById("assessment").style.display="block";

showQuestion();

}

function showQuestion(){

document.getElementById("counter").innerHTML=

`Reflection ${currentQuestion+1} of ${questions.length}`;

document.getElementById("question").innerHTML=

questions[currentQuestion];

document.getElementById("progress").style.width=

((currentQuestion)/questions.length)*100+"%";

let html="";

choices.forEach((choice,index)=>{

html+=`

<div class="option ${answers[currentQuestion]==index?'selected':''}"

onclick="selectAnswer(${index})">

${choice}

</div>

`;

});

document.getElementById("options").innerHTML=html;

}

function selectAnswer(answer){

answers[currentQuestion]=answer;

showQuestion();

}

function nextQuestion(){

if(answers[currentQuestion]==undefined){

alert("Please select an answer.");

return;

}

if(currentQuestion<questions.length-1){

currentQuestion++;

showQuestion();

}

else{

document.getElementById("assessment").innerHTML=`

<h2>🎉 Thank you!</h2>

<p>

Version 3 will automatically calculate your Wellness Snapshot.

</p>

`;

}

}

function previousQuestion(){
<section class="next-steps">

    <h2>Your Next Steps</h2>

    <p>
        Your reflection is just the beginning. Continue your wellbeing journey with these free resources.
    </p>

    <div class="resource-card">

        <h3>📖 The Workplace Wellness Digest</h3>

        <p>
            Read evidence-informed articles on emotional resilience, workplace wellbeing,
            relationships and personal growth.
        </p>

        <a class="resource-button"
           href="https://www.linkedin.com/newsletters/[YOUR-NEWSLETTER-LINK](https://www.linkedin.com/build-relation/newsletter-follow/?entityUrn=7482696130133405696&lipi=urn%3Ali%3Apage%3Ad_flagship3_profile_view_base_contact_details%3Bea8tE2OvQ6qeQ2ZeYbUL8w%3D%3D)"
           target="_blank">
           Read the Latest Edition
        </a>

    </div>

    <div class="resource-card">

        <h3>🎓 Free 3 day Wellness Course</h3>

        <p>
            Continue learning with the free 3 day Wellness Course and develop practical
            skills for improving your wellbeing.
        </p>

        <a class="resource-button"
           href="[YOUR-COURSE-LINK](https://selar.com/4221mc3b71)"
           target="_blank">
           Start the Free Course
        </a>

    </div>

    <div class="resource-card">

        <h3>💬 Book a Complimentary Consultation</h3>

        <p>
            If you'd like to explore your results in more depth, you're welcome to schedule
            a free 30-minute consultation with Isabel Kinyua.
        </p>

        <a class="resource-button"
           href="[YOUR-BOOKING-LINK](https://scheduler.zoom.us/isabel-kinyua/30-mins-with-isabel)"
           target="_blank">
           Book My Consultation
        </a>

    </div>

</section>

if(currentQuestion>0){

currentQuestion--;

showQuestion();

}

}
.next-steps{
    margin-top:50px;
}

.resource-card{
    background:#ffffff;
    border-radius:16px;
    padding:24px;
    margin:20px 0;
    box-shadow:0 8px 20px rgba(0,0,0,0.08);
}

.resource-card h3{
    margin-top:0;
    color:#1F6F78;
}

.resource-button{
    display:inline-block;
    margin-top:15px;
    background:#1F6F78;
    color:white;
    text-decoration:none;
    padding:12px 20px;
    border-radius:10px;
    font-weight:600;
    transition:0.3s;
}

.resource-button:hover{
    background:#155760;
}

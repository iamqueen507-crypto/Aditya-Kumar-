<!DOCTYPE html>
<html>
<head>
<title>Aditya Kumar | Terminal</title>

<style>
body{
    background:black;
    color:#00ff00;
    font-family: "Courier New", monospace;
    font-size:20px;
    padding:40px;
}

/* Terminal box */
#terminal{
    max-width:700px;
}

/* Text glow (classic) */
#text{
    text-shadow: 0 0 3px #00ff00;
}

/* Cursor */
#cursor{
    display:inline-block;
    width:8px;
    background:#00ff00;
    margin-left:5px;
    animation:blink 1s infinite;
}

/* Blink animation */
@keyframes blink{
    0%{opacity:1;}
    50%{opacity:0;}
    100%{opacity:1;}
}

/* Buttons */
button, a{
    display:inline-block;
    margin-top:25px;
    margin-right:10px;
    padding:8px 18px;
    background:black;
    border:1px solid #00ff00;
    color:#00ff00;
    font-family:monospace;
    text-decoration:none;
    cursor:pointer;
    font-size:16px;
}

button:hover, a:hover{
    background:#00ff00;
    color:black;
}
</style>
</head>

<body>

<div id="terminal">
    <div id="text"></div><span id="cursor"></span>

    <br>

    <button onclick="rate()">Rate Website</button>
    <a href="https://www.youtube.com/@THEARTOFCHILLL" target="_blank">Visit YouTube Channel</a>
</div>

<script>

let message = [
" I AM ADITYA KUMAR",
"",
"I READ IN CLASS 7",
"",
" IN DON BOSCO SCHOOL, MADHOPARA, PURNEA",
"",
"IT IS MY FIRST WEBSITE",
"",
"RATE IT OUT OF 10",
"",
"ON MY YOUTUBE CHANNEL: @THEARTOFCHILLL"
];

let line = 0;
let char = 0;
let speed = 40;

function typeWriter(){

    if(line < message.length){

        if(char < message[line].length){

            document.getElementById("text").innerHTML += message[line].charAt(char);
            char++;
            setTimeout(typeWriter, speed);

        } else {

            document.getElementById("text").innerHTML += "<br>";
            line++;
            char = 0;
            setTimeout(typeWriter, 250);
        }
    }
}

typeWriter();

/* Rating */
function rate(){
    let rating = prompt("Please rate this website out of 10:");
    if(rating){
        alert("Thank you for your feedback: " + rating + "/10");
    }
}

</script>

</body>
</html>

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">


<style>
/* Stylesheet */
body, * {
    margin: 0;
}
body{
    background-color: #232323;
}
h1{
    color: #fff;
}
#container{
    max-width:600px;
    margin:0 auto;
}

.square{
    width:30%;
    background: purple;
    padding-bottom: 30%;
    float:left;
    margin:1.66%;
    border-radius: 15px;
}

#stripe{
    background-color: #fff;
    height: 30px;
    text-align: center;
}

#stripe span{
    color: #1b1e21;
}
.selected{
    background-color: blue;
}
</style>

</head>

<body>

<h1>The Great <span id="colorDisplay">RGB</span> Color Game</h1>

<div id="stripe">
    <button id="reset">New Colors</button>
    <span id="message"></span>
    <button id="easyButton">Easy</button>
    <button id="hardButton" class="selected">Hard</button>
</div>


<div id="container">
    <div class="square"></div>
    <div class="square"></div>
    <div class="square"></div>
    <div class="square"></div>
    <div class="square"></div>
    <div class="square"></div>
</div>

<script src="./script.js" type="text/javascript"></script>

</body>
</html>
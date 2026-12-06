# Ex.06 Design of a Standard Calculator
## Date:27/11/26

## AIM:
To design a web application for a standard calculator with minimum five operations using JavaScript.

## DESIGN STEPS:

### Step 1:
Clone the github repository and create Django admin interface.

### Step 2:
Change settings.py file to allow request from all hosts.

### Step 3:
Use CSS for creating attractive colors.

### Step 4:
Write JavaScript program for implementing five different operations.

### Step 5:
Validate the HTML and CSS code.

### Step 6:
Publish the website in Localhost.

## PROGRAM :
calculator.html
```
<html>
<head>
    <title>Calculator</title>
    <link rel="stylesheet" href="calculator.css">
    <script src="calculator.js" defer></script>
</head>
<body>
    <h2>YAZHINIKA - 26004619</h2>
    <div class="calculator">
        <input type="text" id="display" disabled>
        <div class="buttons">
            <button onclick="clearDisplay()">C</button>
            <button onclick="deleteLast()">DEL</button>
            <button onclick="appendValue('%')">%</button>
            <button onclick="appendValue('/')">/</button>

            <button onclick="appendValue('9')">9</button>
            <button onclick="appendValue('8')">8</button>
            <button onclick="appendValue('7')">7</button>
            <button onclick="appendValue('*')">X</button>

            <button onclick="appendValue('6')">6</button>
            <button onclick="appendValue('5')">5</button>
            <button onclick="appendValue('4')">4</button>
            <button onclick="appendValue('-')">-</button>

            <button onclick="appendValue('3')">3</button>
            <button onclick="appendValue('2')">2</button>
            <button onclick="appendValue('1')">1</button>
            <button onclick="appendValue('+')">+</button>

            <button onclick="appendValue('0')">0</button>
            <button onclick="appendValue('.')">.</button>
            <button class="equal" onclick="calculate()">=</button>
        </div>
    </div>
</body>
</html>
```

calculator.css
```
body {
    background-color: plum;
    text-align: center;
    margin: 0;
    display: flex;
    flex-direction: column;
    align-items: center;
}
h2 {
    padding: 20px;
    color: white;
}
.calculator {
    background-color: palevioletred;
    width: 300px;
    padding: 20px;
    margin-top: 50px;
}
#display {
    width: 95%;
    height: 50px;
    margin-bottom: 15px;
    font-size: 25px;
    text-align: right;
}
.buttons {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 10px;
}
button {
    width: 65px;
    height: 50px;
    background-color: wheat ;
    color: rgb(85, 83, 83);
    border: none;
    font-size: 18px;
}
button:hover {
    background-color: palegoldenrod;
}
.equal {
    background-color: whitesmoke;
    color: rgb(31, 30, 30);
}
.equal:hover {
    background-color: white;
}
```

calculator.js
```
function appendValue(value) {
    document.getElementById('display').value += value;
}
function clearDisplay() {
    document.getElementById('display').value = '';
}
function deleteLast() {
    let display = document.getElementById('display');
    display.value = display.value.slice(0, -1);
}
function calculate() {
    let display = document.getElementById('display');
    try {
        display.value = eval(display.value);
    }
    catch {
        display.value = 'Error';
    }
}
```

## OUTPUT:
![![alt text](image.png)]

## RESULT:
The program for designing a standard calculator using HTML, CSS and JavaScript is executed successfully.

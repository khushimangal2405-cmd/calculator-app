<template>
  <div class="calculator">
    <h1>Calculator</h1>
    <p class="subtitle">Simple Calculator using Vue.js</p>
<p class="history">{{ history }}</p>
    <input v-model="display" class="display" readonly />

    <div class="buttons">
    <button @click="clearDisplay" class="clear-btn">C</button>
<button @click="backspace">⌫</button>
<button @click="append('%')">%</button>
<button @click="append('/')">÷</button>

<button @click="append('7')">7</button>
<button @click="append('8')">8</button>
<button @click="append('9')">9</button>
<button @click="append('*')">×</button>

<button @click="append('4')">4</button>
<button @click="append('5')">5</button>
<button @click="append('6')">6</button>
<button @click="append('-')">−</button>

<button @click="append('1')">1</button>
<button @click="append('2')">2</button>
<button @click="append('3')">3</button>
<button @click="append('+')">+</button>
<button @click="append('0')">0</button>
<button @click="append('.')">.</button>
<button @click="calculate" class="equal-btn">=</button>
<p class="footer">Made by Khushi Mangal ❤️</p>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from "vue";
const display = ref("");
const history = ref("");
function append(value) {
  display.value += value;
}

function clearDisplay() {
  display.value = "";
}
function backspace() {
  display.value = display.value.slice(0, -1);
}
function calculate() {
  try {
    const expression = display.value;
    display.value = eval(display.value).toString();
    history.value = expression + " = " + display.value;
  } catch {
    display.value = "Error";
  }
}
function handleKey(event) {
  const key = event.key;

  if (!isNaN(key) || "+-*/.%".includes(key)) {
    append(key);
  } else if (key === "Enter") {
    calculate();
  } else if (key === "Backspace") {
    backspace();
  } else if (key === "Escape") {
    clearDisplay();
  }
}

onMounted(() => {
  window.addEventListener("keydown", handleKey);
});

onUnmounted(() => {
  window.removeEventListener("keydown", handleKey);
});
</script>

<style>
body {
  background: #111;
  color: white;
  font-family: Arial;
}

.calculator {
  width: 320px;
  margin: 50px auto;
  background: #222;
  padding: 20px;
  border-radius: 12px;
  box-shadow: 0 0 20px skyblue;
}

h1 {
  text-align: center;
  color: skyblue;
}

.display {
  width: 100%;
  height: 60px;
  font-size: 28px;
  margin-bottom: 20px;
  text-align: right;
  padding: 10px;
  border: none;
  border-radius: 10px;
  background: white;
  color: black;
  box-sizing: border-box;
}

.buttons {
  display: grid;
  grid-template-columns: repeat(4,1fr);
  gap: 10px;
}

button {
  padding: 15px;
  font-size: 20px;
  cursor: pointer;
  border: none;
  border-radius: 10px;
  background: linear-gradient(45deg, #00c6ff, #0072ff);
  color: white;
  transition: 0.3s;
}

button:hover {
  transform: scale(1.05);
  box-shadow: 0 0 15px skyblue;
}
.history{
  color: skyblue;
  text-align: right;
  margin-bottom: 10px;
  font-size: 16px;
}
.clear-btn{
  background:#ff4d4d;
}

.clear-btn:hover{
  box-shadow:0 0 15px red;
}
.equal-btn{
  background:#28a745;
}

.equal-btn:hover{
  box-shadow:0 0 15px lime;
}
@media (max-width: 500px) {
  .calculator {
    width: 95%;
    padding: 15px;
  }

  .display {
    font-size: 22px;
    height: 55px;
  }

  button {
    padding: 12px;
    font-size: 18px;
  }

  h1 {
    font-size: 28px;
  }
}
.subtitle{
  text-align:center;
  color:#bbb;
  margin-bottom:15px;
  font-size:15px;
}

.footer{
  text-align:center;
  margin-top:20px;
  color:skyblue;
  font-size:14px;
}
</style>
<script setup lang="ts">
import { ref } from 'vue'
import Soma from './components/soma.vue'
import Sub from './components/sub.vue'
import Mult from './components/mult.vue'
import Div from './components/div.vue'

let showSoma = ref(false)
let showSub = ref(false)
let showMult = ref(false)
let showDiv = ref(false)

function soma() {
  showSoma.value = true
  showSub.value = false
  showMult.value = false
  showDiv.value = false
}

function sub() {
  showSoma.value = false
  showSub.value = true
  showMult.value = false
  showDiv.value = false
}

function mult() {
  showSoma.value = false
  showSub.value = false
  showMult.value = true
  showDiv.value = false
}

function div() {
  showSoma.value = false
  showSub.value = false
  showMult.value = false
  showDiv.value = true
}
</script>

<template>
  <h1>Calculadora</h1>
  <p>Execute as quatro operaçoes básicas</p>

  <div class="container">
    <h2>Esolha a operação</h2>
    <button @click="soma">+</button>
    <button @click="sub">-</button>
    <button @click="mult">*</button>
    <button @click="div">/</button>
  </div>

  <Soma v-if="showSoma" />
  <Sub v-if="showSub" />
  <Mult v-if="showMult" />
  <Div v-if="showDiv" />
</template>

<style>
* {
  background-color: #e3a7e9;
}

body {
  display: flex;
  flex-direction: column; 
  align-items: center;  
  justify-content: center;
  min-height: 100vh;     
  text-align: center;
}

h1 {
  text-align: center;
  color: #fff;
  font-size: 3rem;
  margin-top: 2rem;
  color: #8e44ad;
}

p {
  text-align: center;
  color: #fff;
  font-size: 1.5rem;
  margin-top: 1rem;
}

h2 {
  text-align: center;
  color: #fff;
  font-size: 2rem;
  margin-top: 1rem;
  color: #b76bc4;
}

 button {
  background-color: #8e44ad;
  color: #e3a7e9;
  border: none;
  padding: 10px 20px;
  margin: 10px;
  font-size: 1.5rem;
  border-radius: 25px;
}

input {
  width: 180px;
  height: 40px;
  background-color: white;
  border: 2px solid #e5a5ed;
  border-radius: 10px;
  padding: 0 12px;
  font-size: 16px;
  color: #D08AD8;
}

</style>

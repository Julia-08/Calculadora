<script setup lang="ts">
import { ref } from 'vue'


const valorX = ref(0);
const valorY = ref(0);
const resultado = ref(0);

function calcularSoma() {
  resultado.value = valorX.value + valorY.value;
}
</script>

<template>
    <h2>Soma</h2>
    <div>
        <input type="number" v-model="valorX" placeholder="Digite o primeiro número" />
        <input type="number" v-model="valorY" placeholder="Digite o segundo número" />
        <br/>
        <button @click="calcularSoma">Calcular</button>
    </div>

    <div>
        <p>Resultado é <br/>{{ resultado }}</p>
    </div>

</template>

<style></style>
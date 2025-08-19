<script setup>
import { ref } from 'vue'
const montop = ref(0)
const montod = ref(0)
const dolares = ref(0)
const pesos = ref(0)
const calcularpesos = () => {
  if (montod.value && montop.value) {
    pesos.value = (parseFloat(montod.value) * 1300).toFixed(0)
  } else {
    pesos.value = 0
  }
}
const calcularDolares = () => {
  if (montop.value && montod.value) {
    dolares.value = (parseFloat(montop.value) / 1300).toFixed(0)
  } else {
    dolares.value = 0
  }
}
</script>
<template>
  <h1>Ejercicio 2</h1>
  <h1> El valor del dolar es {{ dolares }}</h1>
  <form action="">
  <label for="montop">Ingresar el monto en pesos que tiene:</label>
  <input v-model="montop" id="montop" name="montop" required>
  
  <label for="montod">Ingrese el monto en dolares:</label>
  <input v-model="montod" id="montod" name="montod" required>
  <button @click.prevent="calcularDolares">Calcular cuantos Dolares podes comprar</button>
  <p>Podes comprar: {{ dolares }} dolares</p>
  <button @click.prevent="calcularpesos">Calcular cuantos pesos tendrias si vendes los dolares</button>
  <p>Si vendes los dolares tendrias: {{ pesos }} pesos</p>
 </form>
</template>
<style>
@media (min-width: 1024px) {
  .about {
    min-height: 100vh;
    display: flex;
    align-items: center;
  }
}
</style>

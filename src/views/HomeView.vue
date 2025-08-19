<script setup>
import { ref } from 'vue'
const nota1 = ref("")
const nota2 = ref("")
const nota3 = ref("")
const promedio = ref(0)


</script>

<template>
  <h1>Ejercicio 1</h1>
  <form action="">
    <label for="nota1">Ingrese la primer nota:</label>
    <input type="number" v-model="nota1" id="nota" name="nota" required>
    
    <label for="nota2">Ingrese la segunda nota:</label>
    <input type="number" v-model="nota2" id="nota" name="nota" required>

    <label for="nota3">Ingrese la tercer nota:</label>
    <input type="number" v-model="nota3" id="nota" name="nota" required>
    
  </form>
  <p>El promedio es: {{ promedio= (nota1+nota2+nota3)/3 }}</p>
  <p v-if="promedio === 0">No se ha calculado el promedio</p>
  <p v-else-if="promedio >= 7">Promocionado</p>
  <p v-else-if="promedio >= 4 && promedio < 7">Regular</p>
  <p v-else>Reprobado</p>
  <p v-if="nota1>nota2 && nota1>nota3"> La nota mayor es {{ nota1 }}</p>
  <p v-else-if="nota2>nota1 && nota2>nota3"> La nota mayor es {{ nota2 }}</p>
  <p v-else-if="nota3>nota1 && nota3>nota2"> La nota mayor es {{ nota3 }}</p>
  <p v-else>Las notas son iguales</p>
  <p v-if="nota1<nota2 && nota1<nota3"> La nota menor es {{ nota1 }}</p>
  <p v-else-if="nota2<nota1 && nota2<nota3"> La nota menor es {{ nota2 }}</p>
  <p v-else-if="nota3<nota1 && nota3<nota2"> La nota menor es {{ nota3 }}</p>
  <p v-else>Las notas son iguales</p>
</template>

<style>
h1 {
  text-align: center;
  color: #333;
}

</style>

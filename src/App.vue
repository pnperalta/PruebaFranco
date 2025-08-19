<script setup>
import { RouterLink, RouterView } from 'vue-router'
</script>

<template>
  <header style="display: block;">
    <h1>EJERCICIOS PROGRAMACION</h1>
    <nav style="justify-self: center;">
      <RouterLink to="/">Ejercicio 1</RouterLink>
      <RouterLink to="/ejedos">Ejercicio 2</RouterLink>
      <RouterLink to="/ejetres">Ejercicio 3</RouterLink>
    </nav>
  </header>
  <RouterView />
</template>

<style>
h1 {
  text-align: center;
  color: #333;
}
body {
  background-color: aliceblue;
  font-family: 'Arial', sans-serif;
}
</style>
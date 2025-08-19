<script setup>
import { ref } from 'vue'
const monto = ref(0)
const gine = ref(0)
const trauma = ref(0)
const pediatria = ref(0)
const suma = ref(0)
const calcularDivision = () => {
  if (monto.value) {
    gine.value = monto.value * 0.40
    trauma.value = monto.value * 0.30
    pediatria.value = monto.value * 0.30
    console.log(`El monto ingresado es: ${monto.value}`);
  }
  else {
        gine.value = 0
        trauma.value = 0
        pediatria.value = 0
        console.log("No se ha ingresado un monto válido");
    }
    suma.value = parseFloat(gine.value) + parseFloat(trauma.value) + parseFloat(pediatria.value)
}
</script>
<template>
    <h1>Ejercicio 3</h1>
    <form action="">
        <label for="monto">Ingresar el monto total del presupuesto:</label>
        <input v-model="monto" id="montp" name="monto" required>
        <button @click.prevent="calcularDivision">Calcular Distribución</button>
        <p> El monto para Ginecología es: {{ gine }}</p>
        <p> El monto para Traumatología es: {{ trauma }}</p>
        <p> El monto para Pediatría es: {{ pediatria }}</p>
        <p> La suma de los montos es: {{ suma }}</p>
        <p v-if="suma == monto">Si coincide con el presupuesto inicial</p>
        <p v-else>La suma no coincide con el presupuesto inicial</p>
    </form>
</template>
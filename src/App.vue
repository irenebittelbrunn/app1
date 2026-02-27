<script setup>
import { ref } from 'vue';
const contador = ref(Number(0));
const numero = ref(1)
function incrementar() {
  contador.value += Number(numero.value)
  if (contador.value > 10){
    contador.value = 10
  }
}
function decrementar() {
  contador.value -= Number(numero.value)
  if (contador.value < 0){
    contador.value = 0
  }
}
</script>

<template>
  <div>
    <h1>
      Contador: {{ contador }}
    </h1>
    <label for="numero">A quantidade a ser decrementada/incrementada é <input type="number" v-model="numero"></label>
    <button @click="incrementar">Incrementar</button>
    <button @click="decrementar">Decrementar</button>
    <p v-if="contador == 10">Valor máximo!</p>
    <p v-if="contador == 0">Valor mínimo!</p>
  </div>
</template>

<style scoped>
button{
padding: 20px;
background-color: red;
color: white;
border-radius: 30px;
font-size: 20px;
}
h1{
  text-align: center;
  font-size: 100px;
}
label{
  font-size: 30px;
  text-align: center;
}
input{
  border-radius: 30px;
  background-color: red;
  color: white;
  text-align: center;
  padding: 10px;
  font-size: 20px;
}
p{
  font-size: 30px;
}
</style>



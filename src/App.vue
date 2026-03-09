<script setup>
import {ref} from 'vue'
const valor= ref(0);
const ver= ref (false);




function incrementar() {
if(valor.value<10){
  valor.value+= Number(numero.value)
}if(valor.value>10){
  valor.value= 10;
}


} function decrementar() {
  if(valor.value>0){
    valor.value-= Number(numero.value)
  } if(valor.value<0){
    valor.value= 0;
  }
}

function aparecer(){
if(valor.value === 10 ){

} else if (valor.value === 0){
  ver= false;
}
  }


  

</script>

<template>
  <label for="numero">o valor atual é:{{valor}}</label>
  <input type="number" id="numero" min="0" max="10">
  <button :disabled= "valor<=0"@click="decrementar">decrementar</button>
  <button :disabled= "valor>=10" @click="incrementar">incrementar</button>
  <p v-if="valor===0">valor mínimo atingido</p>
  <p v-if="valor===10">valor máximo atingido</p>
</template>

<style scoped>
</style>

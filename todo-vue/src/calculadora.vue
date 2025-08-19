<script setup>

import { reactive } from 'vue'
import Header from './components/Header.vue'
import CardOptions from './components/CardOptions.vue'

const estado = reactive({
  num1: '',
  num2: '',
  operacao: '',
  erro: ''
})

function calcular() {
  estado.erro = ''
  
  const num1 = Number(estado.num1)
  const num2 = Number(estado.num2)
  const operacao = estado.operacao

  switch(operacao) {
    case 'somar':
      return num1 + num2
    case 'subtracao':
      return num1 - num2
    case 'multiplicacao':
      return num1 * num2
    case 'divisao':
      if (num2 === 0) {
        estado.erro = 'Divisão por zero não é permitida.'
        return null
      }
      return num1 / num2
    case '--':
      estado.erro = 'Nenhuma operação selecionada.'
      return 'Erro'
    default:
      estado.erro = 'Operação invalida.'
      return 'Erro'  
  }
}
</script>

<template>
  <div>
    <Header />
    <CardOptions :calcular="calcular" :estado="estado" />
  </div>

</template>
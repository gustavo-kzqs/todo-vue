<script setup>
const props = defineProps({
    calcular: Function,
    estado: Object
})
</script>

<template>
    <div class="container">
        <select v-model="props.estado.operacao">
            <option value="--" disabled selected>Selecione a operação</option>
            <option value="somar">Somar</option>
            <option value="subtracao">Subtrair</option>
            <option value="multiplicacao">Multiplicar</option>
            <option value="divisao">Dividir</option>
        </select>
        <input type='number' placeholder="Insira um numero" v-model="props.estado.num1">
        <input type='number' placeholder="Insira outro numero" v-model="props.estado.num2" />
        <h3>Resultado: {{ props.calcular() }}</h3>
        <div v-if="props.estado.erro" style="color: red;">{{ props.estado.erro }}</div>
    </div>
</template>

<style scoped>
.container {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    min-height: 60vh;
}

select, input {
    margin: 5px;
    padding: 8px;
    border: 1px solid #ccc;
    border-radius: 4px;
    font-size: 16px;
    background-color: #fff; 
    width: 250px;           
    box-sizing: border-box;
}
</style>
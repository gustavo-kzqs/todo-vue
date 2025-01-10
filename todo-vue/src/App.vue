<script setup>
import {reactive} from "vue";

const estado = reactive({
    filtro: 'todas',
    tarefaTemporaria: '',
    tarefas: [{
        titulo: 'Estudar ES6',
        finalizada: false,
    },
    {
        titulo: 'Sass',
        finalizada: false,
    },
    {
        titulo: 'Treinão',
        finalizada: true,
    }
]
})

const getTarefaPendente = () => {
   return estado.tarefas.filter(tarefa => !tarefa.finalizada)
}
const getTarefaFinalizadas = () => {
    return estado.tarefas.filter(tarefa => tarefa.finalizada)
}


const  getTarefaFiltrada = () => {
    const {filtro} = estado;

    switch (filtro) {
        case 'pendentes':
            return getTarefaPendente();
        case 'finalizadas':
            return getTarefaFinalizadas();
        default : 
            return estado.tarefas;        
    }
}

const cadastraTarefa = () => {
    const tarefaNova = {
        titulo: estado.tarefaTemporaria,
        finalizada: false,
    }
    estado.tarefas.push(tarefaNova);
    estado.tarefaTemporaria = '',
}

</script>

<template>
 <div class="container">
    <header class="p-5 mb-4 bg-light rounded-3">
        <h1>Minhas tarefas</h1>
        <p>
            Você possui {{ getTarefaPendente().length }} tarefas pendentes
        </p>
    </header>
 <form @submit.prevent="cadastraTarefa">
    <div class="row">
        <div class="col">
            <input :value="estado.tarefaTemporaria" @change="evento => estado.tarefaTemporaria = evento.target.value" required class="form-control" type="text" placeholder="Digite a descrição da tarefa">
        </div>
        <div class="col-md-1">
            <button type="submit" class="btn btn-primary">Cadastrar</button>
        </div>
        <div class="col-md-2">
            <select @change="evento => estado.filtro = evento.target.value" class="form-control">
                <option value="todas">Todas tarefas</option>
                <option value="pendentes">Pendentes</option>
                <option value="finalizadas">Finalizadas</option>
            </select>
        </div>
    </div>
 </form>
 <ul class="list-group mt-4">
    <li class="list-group-item" v-for="tarefa in getTarefaFiltrada()">
        <input @change="evento => tarefa.finalizada = evento.target.checked" :checked="tarefa.finalizada" :id="tarefa.titulo" type="checkbox">
        <label :class="{done: tarefa.finalizada===true}" class="ms-3" :for="tarefa.titulo">{{ tarefa.titulo }}</label>
    </li>
 </ul>

</div>
</template>

<style scoped>
.done{
    text-decoration: line-through;
}
</style>

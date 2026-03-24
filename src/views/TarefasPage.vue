<template>
  <ion-page>
    <ion-header>
      <ion-toolbar>
        <ion-buttons slot="start">
          <ion-back-button default-href="/home"></ion-back-button>
        </ion-buttons>
        <ion-title>Tarefas</ion-title>
      </ion-toolbar>
    </ion-header>

    <ion-content class="ion-padding">
      <ion-item>
        <ion-input v-model="novaTarefa" placeholder="Digite uma tarefa"></ion-input>

        <ion-button @click="adicionarTarefa">
          Adicionar
        </ion-button>
      </ion-item>

      <p v-if="tarefas.length === 0">
        Nenhuma tarefa cadastrada. Adicione a primeira!
      </p>

      <ion-list v-else>
        <ion-item v-for="(tarefa, index) in tarefas" :key="index">
          <ion-label>{{ tarefa }}</ion-label>

          <ion-button color="danger" fill="clear" slot="end" @click="removerTarefa(index)">
            <ion-icon name="trash"></ion-icon>
          </ion-button>
        </ion-item>
      </ion-list>

    </ion-content>
  </ion-page>
</template>



<script setup lang='ts'>
import { useTarefas } from '../composables/useTarefas'
import CardTarefa from '../components/CardTarefa.vue'
const { tarefas, busca, filtroAtivo, filtradas,
  totalPendentes, adicionar, remover, concluir } = useTarefas()
const novaTarefa = ref('')
function adicionarNova() {
  adicionar(novaTarefa.value)
  novaTarefa.value = ''
}
</script>
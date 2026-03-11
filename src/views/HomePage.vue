<template>
  <div class="home">
    <h1>Gereciador de Tarefas</h1>

    <p>
      Organize suas tarefas de forma simples e rápida.
      Adicione, acompanhe e conclua suas atividades do dia.
    </p>
    <router-link to="/tarefas">
      <ion-button>Ir para tarefas</ion-button>
    </router-link>
  </div>
</template>

<script>
  export default {
    name: "HomePage"
  }
</script>

<style scoped>
.home {
  text-align: center;
  margin-top: 50px;
}

button {
  padding: 10px 20px;
  font-size: 16px;
  cursor: pointer;
}
</style>
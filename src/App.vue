<script setup>
import { ref } from 'vue'
import questionPage from './components/question-page.vue'
  const startQuizz = ref(false)
</script>

<template>
  <div class="page_wrapper" v-if="!startQuizz">
    <h1>Bienvenue sur notre quizz</h1>
    <button class="button" @click="startQuizz = true">Lancer le quizz</button>
  </div>
  <questionPage 
  v-else
  @home-click="startQuizz = false"
  ></questionPage>
</template>

<style scoped>
  .page_wrapper {
    margin: auto 0;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    min-height: 100vh;
    gap: 15px;
  }
  .button {
    height: 40px;
    border-radius: 5px;
    border: solid 2px transparent;
    background-color: rgb(0, 153, 224);
    text-transform: uppercase;
    color: white;
    font-size: 16px;
    padding: 0 20px;
    box-shadow: rgba(0, 0, 0, 0.199) 5px 5px 10px;
    transition: .3s;
    font-weight: bold;
    letter-spacing: 1px;
  }
  .button:hover {
    cursor: pointer;
    border: solid 2px rgb(0, 153, 224);
    color: rgb(0, 142, 207);
    background-color: white;
  }
</style>

<script setup>
import { ref , onMounted } from 'vue'
import Question from './question.vue'
import endPage from './end_page.vue'


  const emits = defineEmits(['homeClick'])

  const quizz = ref(null)
  const fetchState = ref('loading')
  const questionIndex = ref(0)
  const quizzTitle = ref('')
  const questions = ref([])
  const score = ref(0)
  const isQuizzDone = ref(false)

  const verifyAnswer = (answer) => {
    if (answer === questions.value[questionIndex.value].correct_answer) {
        score.value++
    } 
    if (questionIndex.value >= questions.value.length - 1) {
        return isQuizzDone.value = true
    }
    questionIndex.value++
  }

  onMounted(() => {
    fetch("/quizz2.json", {
        method: 'GET',
        headers: {
            accept: "json/application"
        }
    })
    .then(r => {
        if (r.ok) {
            return r.json()
        } else {
            throw new Error('Impossible de récupérer le json')
        }
    })
    .then(data => {
        fetchState.value = 'ok'
        quizzTitle.value = data.title
        questions.value = data.questions
        quizz.value = data
    })
    .catch(e => {
        fetchState.value = 'error'
    })
  })
</script>

<template>
  <img src="../img/home.png" alt="" class="home-button" @click="emits('homeClick')">
  <div class="question-page_wrapper"
  v-if="fetchState === 'ok' && !isQuizzDone">
    <h2>{{ quizzTitle }}</h2>
    <Question 
    :question="questions[questionIndex]"
    @sendAnswer="(p) => verifyAnswer(p)"
    :question-index="questionIndex"
    :quizz="quizz"
    /> 
  </div>
  <div v-else-if="fetchState === 'loading'">Loading</div>
  <div v-else-if="fetchState === 'error'">Erreur de chargement de la question</div>
  <endPage
  v-if="isQuizzDone"
  :score = score
  :quizz = quizz
  />
</template>

<style scoped>
  .home-button {
    position: absolute;
    top: 10px;
    left: 10px;
    width: 30px;
    cursor: pointer;
  }
  .question-page_wrapper {
    min-height: 100vh;
    width: auto;
    max-width: 60vw;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: flex-start;
    gap: 30px;
  }
</style>

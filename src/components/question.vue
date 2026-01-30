<script setup>
import Answer from './answer.vue'
import progressBar from './progress_bar.vue'
import { ref } from 'vue'

  const props = defineProps({
    question: Object,
    questionIndex: Number,
    quizz: Object,
  })

  const emits = defineEmits(['sendAnswer'])
  
  const itemSelected = ref(null)
  const changeSelected = (item) => {
    if (itemSelected.value) {
        document.querySelectorAll('.answer_wrapper').forEach(opt => {
            if (opt.querySelector('input').checked && opt.querySelector('label').innerText !== item) {
                opt.querySelector('input').checked = false
            }
        })
    }
    itemSelected.value = item
  }
</script>

<template>
  <form action="" class="question_wrapper">
    <progressBar
    :index="questionIndex"
    :total="quizz.questions.length"
    />
    <h3>{{ question.question }}</h3>
    <ul>
        <Answer 
        v-for="option in question.choices"
        :answer="option"
        :answer-index="question.choices.indexOf(option)"
        :key="option"
        @selected="changeSelected(option)"
        @unselected="itemSelected = null"
        />
    </ul>
    <button class="button" @click.prevent="emits('sendAnswer', itemSelected), itemSelected = null"
    :disabled="!itemSelected"
    :class="{ disabled : !itemSelected }"
    >Valider</button>
  </form>

</template>

<style scoped>
.question_wrapper {
    display: flex;
    flex-direction: column;
    gap: 20px;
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
    letter-spacing: 1px;
  }
  .button:hover {
    cursor: pointer;
    border: solid 2px rgb(0, 153, 224);
    color: rgb(0, 142, 207);
    background-color: white;
  }
  .button.disabled {
    background-color: rgba(0, 153, 224, 0.5);
  }
  .button.disabled:hover {
    background-color: rgba(0, 153, 224, 0.5);
    border: solid 2px transparent;
    color: white;
  }
</style>

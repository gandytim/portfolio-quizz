<script setup>
    const props = defineProps({
        answer: String,
        answerIndex: Number,
    })
    const emits = defineEmits(['selected', 'unselected'])

    const isSelected = e => {
        if (e.currentTarget.checked) {
            emits('selected')
        } else {
            emits('unselected')
        }
    }
</script>

<template>
  <li class="answer_wrapper">
    <input type="checkbox" :id="'checkbox' + answerIndex" @click="isSelected">
    <label :for="'checkbox' + answerIndex">{{ answer }}</label>
  </li>
</template>

<style scoped>
    .answer_wrapper {
        margin-bottom: 5px;
        font-size: 17px;
        list-style: none;
    }
    input {
        margin-right: 10px;
    }
</style>

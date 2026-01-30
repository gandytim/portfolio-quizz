<script setup>
    const props = defineProps({
        score: Number,
        quizz: Object,
    })
</script>

<template>
    <div class="end-page_wrapper">
        <h1 v-if="score >= quizz.minimum_score">{{ quizz.success_message }}</h1>
        <h1 v-else>{{ quizz.failure_message }}</h1>
        <p>Votre score: {{ score }}/{{ quizz.questions.length }}</p>
    </div>
</template>

<style scoped>
    .end-page_wrapper {
        display: flex;
        flex-direction: column;
        height: 100vh;
        justify-content: center;
        align-items: center;
        gap: 15px;
    }
    p {
        font-size: 25px;
    }
</style>
<script setup>
import { ref } from 'vue'
  const props = defineProps({
    index: Number,
    total: Number,
  })
  const progress = ref(0)

  const barWidth = (index, total) => {
    progress.value = (index / total) * 100

    if (progress.value > 100) {
        return 250
    }
    return 250 * progress.value / 100
  } 
</script>

<template>
  <div class="progress_wrapper">
    <div class="bar">
        <div class="full"></div>
        <div class="done" :style="{ width: barWidth(index, total) + 'px' }"></div>
    </div>
    <p>{{ Math.round(progress) }}%</p>
  </div>
</template>

<style scoped>
    .progress_wrapper {
        display: flex;
        align-items: center;
        gap: 15px;
    }
    .bar {
        position: relative;
        height: 5px;
        width: 250px;
    }
    .full {
        position: absolute;
        top: 0;
        left: 0;
        width: 250px;
        height: 5px;
        border-radius: 5px;
        background-color: rgba(0, 153, 224, 0.322);
    }
    .done {
        position: absolute;
        top: 0;
        left: 0;
        height: 5px;
        background-color: rgb(0, 153, 224);
        border-radius: 5px;
    }
</style>

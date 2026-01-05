<script setup>
import { ref } from 'vue'
import { something } from './secondsTransformations'

const titles = {
  untilLessonStart: 'До начала урока',
  untilTypingFinish: 'До конца печатания',
  untilBreakFinish: 'До конца перерыва',
  untilIndependentWorkFinish: 'Самостоятельная работа. До её конца',
  untilLessonFinish: 'До конца урока',
}

let seconds = ref(5)
let showingTitle = ref('untilLessonStart')

function startCountdown() {
  document.activeElement.blur()

  something()

  const interval = setInterval(() => {
    seconds.value--
    console.log(seconds.value)

    if (seconds.value === 0) clearInterval(interval)
  }, 1000)
}
</script>

<template>
  <main class="timer__wrap main cont">
    <p class="timer__wrap__title" @dblclick="cycleTitles" contenteditable>
      {{ titles[showingTitle] }}:
    </p>
    <section class="timer" @keyup.enter="startCountdown">
      <input v-model="minutesText" class="timer__input timer__input__minutes" placeholder="00">:<input v-model="secondsText" class="timer__input timer__input__seconds" placeholder="00">
    </section>
    <p v-if="this.futureHours" class="timer__wrap__time-after-countdown">
      <span class="timer__wrap__time-after-countdown__text">{{ futureHours }} : {{ futureMinutes }}</span>
    </p>
    <p class="timer__wrap__subtitle" contenteditable>
      
    </p>
  </main>
</template>

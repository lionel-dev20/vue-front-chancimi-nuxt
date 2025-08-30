Vous voyez ce code; 
<template>
  <div class="min-h-screen bg-white text-slate-900">

    <header class="max-w-7xl mx-auto px-6 md:px-8 pt-6">
      <nav class="text-sm text-slate-500 flex items-center gap-2">
        <span class="hover:text-slate-700 cursor-pointer">Home</span>
        <span>›</span>
        <span class="hover:text-slate-700 cursor-pointer">Quiz List</span>
        <span>›</span>
        <span class="text-emerald-700 font-medium truncate">{{ quizTitle }}</span>
      </nav>
    </header>

    <div class="max-w-6xl mx-28 px-6 md:px-8 py-8 grid grid-cols-1 lg:grid-cols-[1fr_360px] gap-8">   

      <section>
      <h1 class="text-3xl md:text-4xl font-extrabold mt-6 leading-tight">
        {{ quizTitle }}
      </h1>
        <h2 class="text-lg md:text-xl font-semibold">{{ currentQuestion.text }}</h2>
        <span class="text-slate-500">{{ progressText }}</span>

        <div class="mt-6 space-y-5">
          <button
            v-for="opt in currentQuestion.options"
            :key="opt.id"
            :disabled="isLocked"
            @click="selectOption(opt.id)"
            class="g w-full text-left rounded-lg border-2 transition-all duration-200 focus:outline-none peer"
            :class="optionClass(opt.id)"
          >
            <div class="flex items-center gap-3 p-1">
              <div class="g h-12 w-12 rounded-sm flex items-center justify-center border bg-[#f7f4f4]"
                   :class="badgeClass(opt.id)">
                <span class="font-semibold">{{ opt.label }}</span>
              </div>
              <span class="flex-1 text-lg md:text-xl">{{ opt.text }}</span>
            </div>
          </button>
        </div>

        <div class="mt-8 flex items-center gap-4">
          <button
            class="px-6 py-3 rounded-full font-semibold shadow-sm border-2 transition disabled:opacity-50 disabled:cursor-not-allowed
                   bg-emerald-600 text-white hover:bg-emerald-700"
            :disabled="!selectedOptionId || isLocked"
            @click="submitAnswer"
          >
            Submit Answer
          </button>

          <button
            class="px-5 py-3 rounded-full font-semibold border text-slate-700 hover:bg-slate-50"
            :disabled="currentIndex === 0"
            @click="prevQuestion"
          >
            Précédent
          </button>

          <span class="text-slate-500">{{ progressText }}</span>
        </div>
      </section>

      <aside>

        <div class="rounded-2xl shadow-lg bg-white p-6 text-center">
          <div class="flex flex-col items-center">
            <div class="relative h-36 w-36">
              <svg class="h-36 w-36 -rotate-90" viewBox="0 0 100 100">
                <circle cx="50" cy="50" r="45" stroke="rgb(226 232 240)" stroke-width="10" fill="none"/>
                <circle cx="50" cy="50" r="45" stroke="rgb(16 185 129)" stroke-width="10" fill="none"
                        stroke-linecap="round"
                        :stroke-dasharray="circumference"
                        :stroke-dashoffset="dashOffset"/>
              </svg>
              <div class="absolute inset-0 grid place-items-center">
                <div class="text-center">
                  <div class="text-2xl font-bold">0:{{ remainingSeconds.toString().padStart(2,'0') }}</div>
                </div>
              </div>
            </div>
          </div>
                      <p class="text-base text-slate-500 mt-1">Timer Remaining</p>
        </div>

        <div class="rounded-2xl shadow-lg bg-white mt-6">
          <div
            class="flex items-center justify-between p-5 border-b border-b-[#d1cdcd] rounded-b-2xl cursor-pointer  hover:bg-slate-50"
            @click="toggleAccordion"
          >
            <h3 class="font-semibold">Quiz Questions List</h3>
            <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24"
                 class="h-5 w-5 transition-transform"
                 :class="{ 'rotate-180': accordionOpen }">
              <path fill="currentColor" d="M7 10l5 5 5-5z"/>
            </svg>
          </div>

          <transition name="fade">
            <ul v-show="accordionOpen" class="max-h-[420px] overflow-auto p-4 space-y-3">
              <li v-for="(q, i) in questions" :key="q.id">
                <div
                  class="flex flex-col gap-2 rounded-lg border px-4 py-3 text-sm"
                  :class="questionListClass(i)"
                >
                  <div class="flex justify-between items-center">
                    <span class="truncate">Question {{ i + 1 }}</span>
                    <svg v-if="answers[i] && answers[i].submitted" xmlns="http://www.w3.org/2000/svg"
                         viewBox="0 0 24 24" class="h-4 w-4"
                         :class="answers[i].correct ? 'text-emerald-600' : 'text-rose-600'">
                      <path fill="currentColor" d="M9 16.2l-3.5-3.5l1.4-1.4L9 13.4l7.1-7.1l1.4 1.4z"/>
                    </svg>
                  </div>
                  <div v-if="answers[i].submitted" class="text-xs">
                    <p v-if="answers[i].correct" class="text-emerald-600 font-medium">✔ Bonne réponse</p>
                    <div v-else class="text-rose-600">
                      ✘ Mauvaise réponse<br>
                      <span class="text-slate-600">Votre choix :
                        <span class="font-medium">
                          {{ labelFromOptionId(questions[i], answers[i].selected) || '—' }}
                        </span>
                      </span><br>
                      <span class="text-slate-600">Bonne réponse :
                        <span class="font-medium">
                          {{ labelFromOptionId(questions[i], questions[i].answer) }}
                        </span>
                      </span>
                    </div>
                  </div>
                </div>
              </li>
            </ul>
          </transition>
        </div>
      </aside>
    </div>

    <div v-if="showResults" class="fixed inset-0 bg-black/40 backdrop-blur-sm grid place-items-center p-4 z-50">
      <div class="max-w-3xl w-full bg-white rounded-2xl shadow-xl p-6 md:p-8">
        <h2 class="text-2xl md:text-3xl font-bold">Résultats du Quiz</h2>
        <p class="text-slate-600 mt-1">Score :
          <span class="font-semibold text-emerald-700">{{ score }}</span>
          / {{ totalQuestions }}
        </p>

        <div class="mt-6 flex flex-wrap gap-3">
          <button class="px-5 py-3 rounded-full bg-emerald-600 text-white hover:bg-emerald-700" @click="restart">Recommencer</button>
          <button class="px-5 py-3 rounded-full border hover:bg-slate-50" @click="showResults=false">Fermer</button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup >
import { onMounted, onBeforeUnmount, ref, computed, watch } from 'vue'

const questions = ref([
  {
    id: 1,
    text: 'Reprehenderit In Voluptate Velit Esse Cillum Dolore',
    options: [
      { id: 'A', label: 'A', text: 'Eiusmod Tempor Incididunt Ut' },
      { id: 'B', label: 'B', text: 'Fugiat Nulla Pariatur' },
      { id: 'C', label: 'C', text: 'Voluptatem Accusantium Doloremque' },
      { id: 'D', label: 'D', text: 'Totam Rem Aperiam' }
    ],
    answer: 'A'
  },
  {
    id: 2,
    text: 'Quis autem vel eum iure reprehenderit',
    options: [
      { id: 'A', label: 'A', text: 'Qui in ea voluptate' },
      { id: 'B', label: 'B', text: 'Velit esse quam nihil' },
      { id: 'C', label: 'C', text: 'Molestiae consequatur' },
      { id: 'D', label: 'D', text: 'Vel illum qui dolorem' }
    ],
    answer: 'D'
  }
])

const quizTitle = 'Reprehenderit in voluptate velit esse cillum dolore'
const currentIndex = ref(0)
const selectedOptionId = ref(null)
const isLocked = ref(false)
const answers = ref(questions.value.map(() => ({ selected: null, correct: false, submitted: false })))
const DURATION = 60
const remainingSeconds = ref(DURATION)
let tick = null

const circumference = 2 * Math.PI * 45
const dashOffset = computed(() => circumference * (1 - remainingSeconds.value / DURATION))
const totalQuestions = computed(() => questions.value.length)
const currentQuestion = computed(() => questions.value[currentIndex.value])
const progressText = computed(() => `Question ${currentIndex.value + 1} sur ${totalQuestions.value}`)
const score = computed(() => answers.value.filter(a => a.correct).length)

const accordionOpen = ref(false)
function toggleAccordion() {
  accordionOpen.value = !accordionOpen.value
}

function startTimer() {
  clearInterval(tick)
  remainingSeconds.value = DURATION
  tick = setInterval(() => {
    if (remainingSeconds.value > 0) remainingSeconds.value--
    else {
      clearInterval(tick)
      if (!answers.value[currentIndex.value].submitted) lockAndGrade(null)
      nextQuestion()
    }
  }, 1000)
}

function selectOption(id) {
  if (!isLocked.value) selectedOptionId.value = id
}
function lockAndGrade(sel) {
  isLocked.value = true
  const q = currentQuestion.value
  const chosen = sel ?? selectedOptionId.value
  answers.value[currentIndex.value] = {
    selected: chosen,
    correct: chosen === q.answer,
    submitted: true
  }
}
function submitAnswer() {
  if (!selectedOptionId.value || isLocked.value) return
  lockAndGrade(selectedOptionId.value)
  setTimeout(() => nextQuestion(), 400)
}
function nextQuestion() {
  clearInterval(tick)
  if (currentIndex.value < totalQuestions.value - 1) {
    currentIndex.value++
    selectedOptionId.value = answers.value[currentIndex.value].selected
    isLocked.value = answers.value[currentIndex.value].submitted
    startTimer()
  } else showResults.value = true
}
function prevQuestion() {
  if (currentIndex.value === 0) return
  clearInterval(tick)
  currentIndex.value--
  selectedOptionId.value = answers.value[currentIndex.value].selected
  isLocked.value = answers.value[currentIndex.value].submitted
  startTimer()
}
function labelFromOptionId(q, id) {
  if (!id) return null
  return q.options.find(o => o.id === id)?.label || null
}

function optionClass(id) {
  return selectedOptionId.value === id
    ? 'border-emerald-600 bg-emerald-50'
    : 'border-slate-200 hover:border-emerald-400/80 hover:bg-emerald-50'
}
function badgeClass(id) {
  return selectedOptionId.value === id
    ? 'border-emerald-600 text-emerald-700'
    : 'border-slate-200 text-slate-600'
}
function questionListClass(i) {
  if (i === currentIndex.value) return 'border-slate-300 bg-slate-50'
  if (answers.value[i].submitted) return answers.value[i].correct ? 'border-emerald-200 bg-emerald-50 text-emerald-700' : 'border-rose-200 bg-rose-50 text-rose-700'
  return 'border-slate-200 bg-white text-slate-600'
}

const showResults = ref(false)
function restart() {
  answers.value = questions.value.map(() => ({ selected: null, correct: false, submitted: false }))
  currentIndex.value = 0
  selectedOptionId.value = null
  isLocked.value = false
  showResults.value = false
  startTimer()
}

onMounted(() => startTimer())
onBeforeUnmount(() => clearInterval(tick))
watch(currentIndex, () => {
  selectedOptionId.value = answers.value[currentIndex.value].selected
  isLocked.value = answers.value[currentIndex.value].submitted
})
</script>

<style scoped>
.fade-enter-active, .fade-leave-active { transition: all 0.3s ease; }
.fade-enter-from, .fade-leave-to { max-height: 0; opacity: 0; }
</style>


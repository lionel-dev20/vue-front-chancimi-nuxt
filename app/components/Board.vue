<template>
  <div class="bg-white rounded-lg shadow p-6 space-y-8">
    <!-- SECTION 1: Header + controls -->
    <div>
      <div class="flex items-center justify-between">
        <h2 class="font-semibold text-gray-800">
          DNASTAR Lasergene (DNA sequence assembly and analysis)
        </h2>
      </div>
      <div class="border-b border-b-gray-200 mt-6"></div>

      <div class="mt-6 flex flex-wrap items-center gap-3 ">
              <div class="flex rounded-md overflow-hidden bg-gray-100 p-1 ">
          <button
            :class="[
              'px-12 py-1 text-sm font-medium rounded-md transition',
              activeTab === 'report' ? 'bg-white text-gray-900' : 'bg-gray-100 text-gray-600 hover:bg-gray-200'
            ]"
            @click="activeTab = 'report'"
          >
            Report
          </button>
          <button
            :class="[
              'px-12 py-1 text-sm font-medium transition rounded-md',
              activeTab === 'responses' ? 'bg-white text-gray-900' : 'bg-gray-100 text-gray-600 hover:bg-gray-200'
            ]"
            @click="activeTab = 'responses'"
          >
            Responses
          </button>
        </div>

        <div class="relative">
          <button
            class="flex items-center gap-24 px-4 py-2 rounded-md  bg-gray-100 text-sm text-gray-700  hover:bg-gray-50 transition"
            @click="dropdownOpen = !dropdownOpen"
          >
            <span>{{ selectedAid }}</span>
            <svg
              class="w-4 h-4 transition-transform"
              :class="dropdownOpen ? 'rotate-180' : 'rotate-0'"
              viewBox="0 0 20 20" fill="currentColor"
            >
              <path fill-rule="evenodd" d="M5.23 7.21a.75.75 0 011.06.02L10 10.94l3.71-3.71a.75.75 0 111.06 1.06l-4.24 4.24a.75.75 0 01-1.06 0L5.21 8.29a.75.75 0 01.02-1.08z" clip-rule="evenodd"/>
            </svg>
          </button>

          
          <transition
            enter-active-class="transition duration-200 ease-out"
            enter-from-class="opacity-0 -translate-y-1"
            enter-to-class="opacity-100 translate-y-0"
            leave-active-class="transition duration-150 ease-in"
            leave-from-class="opacity-100 translate-y-0"
            leave-to-class="opacity-0 -translate-y-1"
          >
            <div
              v-if="dropdownOpen"
              class="absolute z-10 mt-2 w-56 rounded-lg border border-gray-200 bg-[#ffffff] shadow-lg overflow-hidden"
            >
              <ul class="py-1">
                <li v-for="item in aidOptions" :key="item"
                    @click="selectAid(item)"
                    class="px-4 py-2 text-sm text-gray-700 hover:bg-gray-50 cursor-pointer transition flex items-center justify-between">
                  <span>{{ item }}</span>
                  <span v-if="item === selectedAid" class="text-green-600 text-xs">●</span>
                </li>
              </ul>
            </div>
          </transition>
        </div>

        <!-- Toggle + icons -->
        <div class="ml-32 flex items-center gap-3">
          <label class="inline-flex items-center gap-2 text-sm text-gray-700 cursor-pointer select-none">
            <button
              @click="historicalData = !historicalData"
              :aria-pressed="historicalData"
              class="relative w-10 h-6 rounded-full transition"
              :class="historicalData ? 'bg-zinc-900' : 'bg-gray-300'"
            >
              <span
                class="absolute top-1 left-1 w-4 h-4 bg-white rounded-full shadow transition"
                :class="historicalData ? 'translate-x-4' : 'translate-x-0'"
              ></span>
            </button>
            <span class=" text-sm font-semibold">Historical data</span>
          </label>

          <button class="p-2 rounded-lg hover:bg-gray-100 transition" title="Share">
           <img class="w-5 h-5 text-gray-700" src="\images\question.png" alt="">
          </button>
          <button class="p-2 rounded-lg hover:bg-gray-100 transition" title="Download">
            <img class="w-5 h-5 text-gray-700" src="\images\upload.png" alt="">
          </button>
        </div>
      </div>
    </div>

        <div class="flex gap-6">
          
          <div class="rounded-xl border border-gray-200 p-7 flex-[1]">
            
          </div>
          <div class="rounded-xl border border-gray-200  p-7 flex-[3]">
            <div class="text-gray-800 font-medium">Overall quationaire score</div>
            <div class="text-sm text-gray-400 mt-1 cursor-pointer">
              View your overall score based on scored qustionnaire responses
            </div>
            <div class="mt-4 grid grid-cols-1 md:grid-cols-[1fr_2fr] md:items-center">
              <div class="flex flex-col gap-1">
                <div class="flex items-center gap-3">
                  <div class="flex justify-center rounded-md mb-1 border border-red-200 items-center h-9 w-9 bg-red-100">
                    <span class="text-zinc-600 text-sm font-semibold">C</span>
                  </div>
                  <span class="text-4xl font-bold mb-2 text-gray-900">73%</span>
                  <span class="inline-flex items-center justify-center px-2.5 py-1 rounded-md text-xs font-semibold bg-green-100 text-green-700">23%</span>
                </div>
                <div class="text-sm text-orange-600 pl-11 font-semibold">Adequate</div>
                <div class="text-xs text-gray-500 pl-11">12 findings</div>
              </div>
              <div class="flex items-center justify-between w-full max-w-sm ml-3">
                <div class="flex flex-col items-center">
                  <div class="flex justify-center rounded-md mb-1 border border-red-200 items-center h-7 w-7 bg-red-100">
                    <span class="text-zinc-600 text-sm">F</span>
                  </div>
                  <div class="w-px h-6 bg-gray-300"></div>
                  <span class="text-sm text-gray-500">0</span>
                </div>

                <div class="w-full mt-2 h-3 bg-[#6a1b1b] rounded"></div>

                <div class="flex flex-col items-center">
                  <div class="flex justify-center rounded-md mb-1 border border-red-200 items-center h-7 w-7 bg-red-100">
                    <span class="text-zinc-600 text-sm">A+</span>
                  </div>
                  <div class="w-px h-6 bg-gray-300"></div>
                  <span class="text-sm text-gray-500">100</span>
                </div>
              </div>
            </div>
          </div>
        </div>

    <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
      
      <div class="rounded-xl border border-gray-200 p-7">
        <div class="flex items-center justify-between mb-4">
          <div class=" flex flex-col">
          <p class="font-medium text-gray-800">Asset overview</p>
          <p class=" text-xs text-gray-400">Visualize the distribution of assets across different groupings </p> </div>
          <span class="text-xs text-gray-500">Group by: type</span>
        </div>

        <div class="flex flex-col items-center">
          <div class="relative w-44 h-44">
            <svg class="w-full h-full -rotate-90" viewBox="0 0 36 36" aria-hidden="true">
              <circle
                v-for="(seg, index) in assetSegments"
                :key="'a-'+index"
                cx="18" cy="18" r="15.9155"
                fill="none" stroke-width="3"
                :stroke="seg.color"
                :stroke-dasharray="`${seg.value - gapPercent} ${gapPercent}`"
                :stroke-dashoffset="calcOffsetWithGap(index, assetSegments)"
                stroke-linecap="butt"
              />
            </svg>
            <div class="absolute inset-0 flex flex-col items-center justify-center">
              <span class="text-2xl font-bold text-gray-900">100</span>
              <span class="text-xs text-gray-500">assets</span>
              <span class="mt-3 inline-flex px-2 py-1 rounded-md text-xs font-semibold bg-red-100 text-red-600">12%</span>
            </div>
          </div>
        </div>
      </div>

      <div class="rounded-xl border border-gray-200  p-7">
        <div><p class="font-medium text-gray-800">SPRS score</p>
        <p class="text-xs text-gray-400">view your score based on the NIST SP 800-171DoD Assessment Methodology</p></div>


        <div class="mt-3 flex gap-2 text-sm">
          <div class="flex items-center gap-2">
            <span class="inline-block w-3 h-3 rounded-sm" style="background:#7a0026"></span>
            <span class="text-gray-700">Not assessed</span>
          </div>
          <div class="flex items-center gap-2">
            <span class="inline-block w-3 h-3 rounded-sm" style="background:#ef4444"></span>
            <span class="text-gray-700">Missing</span>
          </div>
          <div class="flex items-center gap-2">
            <span class="inline-block w-3 h-3 rounded-sm" style="background:#f97316"></span>
            <span class="text-gray-700">Partial</span>
          </div>
          <div class="flex items-center gap-2">
            <span class="inline-block w-3 h-3 rounded-sm" style="background:#22c55e"></span>
            <span class="text-gray-700">Implemented</span>
          </div>
        </div>

        <!-- Ring -->
        <div class="mt-4 flex flex-col items-center">
          <div class="relative w-44 h-44">
            <svg class="w-full h-full -rotate-90" viewBox="0 0 36 36" aria-hidden="true">
              <circle
                v-for="(seg, index) in sprsSegments"
                :key="'s-'+index"
                cx="18" cy="18" r="15.9155"
                fill="none" stroke-width="3"
                :stroke="seg.color"
                :stroke-dasharray="`${seg.value - gapPercent} ${gapPercent}`"
                :stroke-dashoffset="calcOffsetWithGap(index, sprsSegments)"
                stroke-linecap="butt"
              />
            </svg>
            <div class="absolute inset-0 flex flex-col items-center justify-center text-center">
              <span class="text-xl font-bold text-gray-900">-25</span>
              <span class="text-xs text-[#22c55e]">151 controls</span>
              <span class="mt-2 inline-flex px-2 py-1 rounded-md text-xs font-semibold bg-green-100 text-green-700">23%</span>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>
<script setup>
import { ref } from 'vue'

const activeTab = ref('report')

const dropdownOpen = ref(false)
const aidOptions = [
  'AID – Financial aid',
  'Scholarships',
  'Grants',
  'Student Loans'
]
const selectedAid = ref('AID – Financial aid')
function selectAid(val) {
  selectedAid.value = val
  dropdownOpen.value = false
}

const historicalData = ref(false)

// 10 grey segments
const assetSegments = [
  { value: 8,  color: 'hsl(0,0%,88%)' },
  { value: 12, color: 'hsl(0,0%,82%)' },
  { value: 5,  color: 'hsl(0,0%,78%)' },
  { value: 15, color: 'hsl(0,0%,72%)' },
  { value: 10, color: 'hsl(0,0%,68%)' },
  { value: 7,  color: 'hsl(0,0%,62%)' },
  { value: 14, color: 'hsl(0,0%,58%)' },
  { value: 9,  color: 'hsl(0,0%,52%)' },
  { value: 11, color: 'hsl(0,0%,46%)' },
  { value: 9,  color: 'hsl(0,0%,40%)' },
]


const sprsSegments = [
  { value: 1, color: '#22c55e' }, // Implemented
  { value: 2, color: '#ef4444' }, // Missing
  { value: 3, color: '#7a0026' }, // Not assessed
  { value: 4, color: '#f97316' }, // Partial
]

const GAP_PX = 3

const CIRCLE_CIRCUMFERENCE = 100
const gapPercent = (GAP_PX / CIRCLE_CIRCUMFERENCE) * 100

const calcOffsetWithGap = (index, segments) => {
  let totalBefore = 0
  for (let i = 0; i < index; i++) totalBefore += segments[i].value
  return 100 - totalBefore
}
</script>
    
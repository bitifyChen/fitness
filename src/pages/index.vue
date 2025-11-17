<script setup>
import { ref, computed, watch } from 'vue'
import trainingData from '@/data/trainingData.json'

// 假設固定一個 YouTube 影片 ID
const videoId = ref('R0C-S9ZOhzE')
// 表格資料
const tableData = ref(trainingData)
// 當前選擇的 Tab index
const currentTabIndex = ref(0)
// 滾動容器的 DOM 引用
const scrollContainer = ref(null)

// iframe 來源 URL（使用 enablejsapi=1 才能控制）
const playerUrl = computed(
  () => `https://www.youtube.com/embed/${videoId.value}?enablejsapi=1`
)

// 當前選擇的天的資料
const currentDayData = computed(() => tableData.value[currentTabIndex.value])

// player DOM
const player = ref(null)

// 監聽 tab 切換，將滾動條歸零
watch(currentTabIndex, () => {
  if (scrollContainer.value) {
    scrollContainer.value.scrollTop = 0
  }
})

// 影片跳至指定時間
function parseTimeToSeconds(t) {
  if (!t) return 0
  const s = String(t).trim()
  const parts = s.split(':').map((p) => parseInt(p, 10))
  if (parts.length === 1) return parts[0]
  if (parts.length === 2) return parts[0] * 60 + parts[1]
  if (parts.length === 3) return parts[0] * 3600 + parts[1] * 60 + parts[2]
  return 0
}

const jumpTo = (sec) => {
  if (!player.value) return
  sec = parseTimeToSeconds(sec)
  player.value.contentWindow.postMessage(
    JSON.stringify({
      event: 'command',
      func: 'seekTo',
      args: [sec, true]
    }),
    '*'
  )
}
</script>

<template>
  <div class="h-screen bg-gray-100 font-sans flex flex-col">
    <!-- 1. YouTube Player (Fixed Top) -->
    <div class="w-full aspect-video shadow-lg">
      <iframe
        ref="player"
        class="w-full h-full"
        :src="playerUrl"
        frameborder="0"
        allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
        allowfullscreen
      ></iframe>
    </div>

    <!-- 2. Scrollable Content Area -->
    <div
      ref="scrollContainer"
      class="flex-1 flex flex-col overflow-y-auto"
    >
      <!-- Tab Navigation -->
      <div class="bg-white border-b border-gray-200 sticky top-0 z-10">
        <nav class="-mb-px flex justify-around" aria-label="Tabs">
          <button
            v-for="(day, index) in tableData"
            :key="day.name"
            class="w-1/3 shrink-0 border-b-2 py-4 px-1 text-center text-sm font-medium transition-colors duration-200"
            :class="[
              currentTabIndex === index
                ? 'border-indigo-500 text-indigo-600'
                : 'border-transparent text-gray-500 hover:border-gray-300 hover:text-gray-700'
            ]"
            @click="currentTabIndex = index"
          >
            {{ day.name }}
          </button>
        </nav>
      </div>

      <!-- Training Items List -->
      <div class="p-4 sm:p-6 space-y-3 bg-gray-50 flex-1">
        <div
          v-for="item in currentDayData.items"
          :key="item.title"
          class="bg-white rounded-lg shadow-sm p-4 flex items-center space-x-4 cursor-pointer transition-all duration-200 hover:shadow-md hover:scale-[1.02] active:scale-[0.98]"
          @click="jumpTo(item.time)"
        >
          <div
            class="flex-shrink-0 h-12 w-12 rounded-full bg-indigo-100 text-indigo-600 flex items-center justify-center font-bold text-lg"
          >
            {{ item.part.charAt(0) }}
          </div>
          <div class="flex-1 min-w-0">
            <p class="text-base font-semibold text-gray-800 truncate">
              {{ item.title }}
            </p>
            <p class="text-sm text-gray-500 truncate">
              {{ item.group }}
            </p>
          </div>
          <div class="text-right">
            <div
              class="text-sm font-mono text-gray-700 bg-gray-100 px-2 py-1 rounded"
            >
             {{ item.weight }}
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<route>
meta:
  layout: empty
</route>

<style scoped>
/* For Webkit-based browsers (Chrome, Safari) */
::-webkit-scrollbar {
  width: 8px;
}

::-webkit-scrollbar-track {
  background: #f1f1f1;
}

::-webkit-scrollbar-thumb {
  background: #c4c4c4;
  border-radius: 10px;
}

::-webkit-scrollbar-thumb:hover {
  background: #a8a8a8;
}
</style>

<template>
  <div class="flex h-screen">
    <!-- Sidebar -->
    <div class="w-72 bg-gray-900 p-4 flex flex-col gap-4 overflow-y-auto">
      <h1 class="text-xl font-bold text-blue-400">天文星图渲染器</h1>

      <!-- Search -->
      <div>
        <input v-model="store.searchQuery" placeholder="搜索天体..." class="w-full bg-gray-800 rounded px-3 py-2 text-sm" />
        <div v-if="store.filteredStars.length" class="mt-1">
          <div v-for="s in store.filteredStars" :key="s.name"
            @click="store.selectedStar = s"
            class="bg-gray-800 p-2 rounded mt-1 cursor-pointer hover:bg-gray-700 text-sm">
            {{ s.name }} <span class="text-gray-400">mag {{ s.mag }}</span>
          </div>
        </div>
      </div>

      <!-- Time Travel -->
      <div>
        <label class="text-gray-400 text-xs">时间旅行</label>
        <input type="datetime-local" v-model="dateStr" @input="updateDate"
          class="w-full bg-gray-800 rounded px-3 py-2 text-sm" />
      </div>

      <!-- Location -->
      <div>
        <label class="text-gray-400 text-xs">纬度: {{ store.latitude.toFixed(1) }}°</label>
        <input type="range" v-model.number="store.latitude" min="-90" max="90" step="0.1" class="w-full" />
      </div>

      <!-- Zoom -->
      <div>
        <label class="text-gray-400 text-xs">缩放: {{ store.zoom.toFixed(1) }}x</label>
        <input type="range" v-model.number="store.zoom" min="0.3" max="3" step="0.1" class="w-full" />
      </div>

      <!-- Toggles -->
      <div class="flex flex-col gap-2">
        <label class="flex items-center gap-2 text-sm">
          <input type="checkbox" v-model="store.showLabels" /> 星名标签
        </label>
        <label class="flex items-center gap-2 text-sm">
          <input type="checkbox" v-model="store.showConstLines" /> 星座连线
        </label>
        <label class="flex items-center gap-2 text-sm">
          <input type="checkbox" v-model="store.showGrid" /> 坐标网格
        </label>
      </div>

      <!-- Constellation Info -->
      <div v-if="store.selectedConstellation" class="bg-gray-800 rounded-xl p-3">
        <div class="flex items-center justify-between">
          <h3 class="text-cyan-400 font-bold">{{ store.selectedConstellation.nameCn }}</h3>
          <button @click="store.selectConstellation(null)" class="text-gray-500 hover:text-gray-300 text-xs">✕</button>
        </div>
        <p class="text-xs text-cyan-200 mt-1">{{ store.selectedConstellation.name }}</p>
        <div class="text-xs text-gray-300 mt-2 space-y-1">
          <p>主星数: {{ store.selectedConstellation.stars.length }} 颗</p>
          <p>连线数: {{ store.selectedConstellation.lines.length }} 条</p>
          <p>包含恒星:</p>
          <div class="pl-2 text-cyan-200">
            <div v-for="idx in store.selectedConstellation.stars" :key="idx"
              @click="store.selectedStar = store.STARS[idx]"
              class="py-0.5 cursor-pointer hover:text-amber-400">
              • {{ store.STARS[idx].name }}
              <span class="text-gray-500">(mag {{ store.STARS[idx].mag }})</span>
            </div>
          </div>
        </div>
      </div>

      <!-- Star Info -->
      <div v-if="store.selectedStar" class="bg-gray-800 rounded-xl p-3">
        <div class="flex items-center justify-between">
          <h3 class="text-amber-400 font-bold">{{ store.selectedStar.name }}</h3>
          <button @click="store.selectedStar = null" class="text-gray-500 hover:text-gray-300 text-xs">✕</button>
        </div>
        <div class="text-xs text-gray-300 mt-2 space-y-1">
          <p>赤经: {{ store.selectedStar.ra.toFixed(2) }}h</p>
          <p>赤纬: {{ store.selectedStar.dec.toFixed(2) }}°</p>
          <p>视星等: {{ store.selectedStar.mag }}</p>
          <p>光谱型: {{ store.selectedStar.spectral }}</p>
          <p v-if="store.findConstellationByStar(store.selectedStar)"
             class="text-cyan-300 cursor-pointer hover:underline pt-1"
             @click="store.selectConstellation(store.findConstellationByStar(store.selectedStar))">
            → 所属星座: {{ store.findConstellationByStar(store.selectedStar)?.nameCn }}
          </p>
        </div>
      </div>

      <!-- Constellation list -->
      <div class="text-xs">
        <h4 class="text-gray-400 mb-1">可见星座（点击高亮）</h4>
        <div v-for="c in store.CONSTELLATIONS" :key="c.name"
          @click="store.selectConstellation(store.selectedConstellation?.name === c.name ? null : c)"
          :class="[
            'py-1.5 px-2 rounded cursor-pointer transition-colors mt-0.5',
            store.selectedConstellation?.name === c.name
              ? 'bg-cyan-900/60 text-cyan-300 border border-cyan-600/50'
              : 'text-gray-300 hover:bg-gray-800'
          ]">
          <span class="font-medium">{{ c.nameCn }}</span>
          <span class="text-gray-500 ml-1">({{ c.name }})</span>
        </div>
      </div>

      <div class="text-xs text-gray-500 mt-auto">
        LST: {{ store.localSiderealTime.toFixed(2) }}h
      </div>
    </div>

    <!-- Sky Canvas -->
    <div class="flex-1 relative">
      <StarCanvas />
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import { useSkyStore } from './store/sky'
import StarCanvas from './components/StarCanvas.vue'

const store = useSkyStore()
const dateStr = ref(new Date().toISOString().slice(0, 16))
function updateDate() { store.viewDate = new Date(dateStr.value) }
</script>

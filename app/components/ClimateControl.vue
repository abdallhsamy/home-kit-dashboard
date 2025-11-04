<template>
  <div class="backdrop-blur-sm bg-white/10 border border-white/20 rounded-2xl p-6">
    <h2 class="text-2xl font-bold text-white mb-6">🌡️ Climate</h2>
    
    <div class="grid grid-cols-2 gap-6 mb-6">
      <!-- Current Temperature -->
      <div class="bg-white/5 rounded-xl p-6 border border-white/10 text-center">
        <div class="text-white/60 text-sm mb-2">Current</div>
        <div class="text-4xl font-bold text-white mb-2">{{ temperature }}°C</div>
        <div class="text-white/60 text-sm">Humidity {{ humidity }}%</div>
      </div>
      
      <!-- Target Temperature -->
      <div class="bg-white/5 rounded-xl p-6 border border-white/10 text-center">
        <div class="text-white/60 text-sm mb-2">Target</div>
        <div class="text-4xl font-bold text-white mb-2">{{ targetTemp }}°C</div>
        <div class="flex items-center justify-center gap-2 mt-4">
          <button
            @click="adjustTemp(-1)"
            class="w-10 h-10 rounded-lg bg-white/10 hover:bg-white/20 text-white flex items-center justify-center transition"
          >
            −
          </button>
          <button
            @click="adjustTemp(1)"
            class="w-10 h-10 rounded-lg bg-white/10 hover:bg-white/20 text-white flex items-center justify-center transition"
          >
            +
          </button>
        </div>
      </div>
    </div>
    
    <!-- Temperature Control Slider -->
    <div class="bg-white/5 rounded-xl p-6 border border-white/10">
      <div class="flex items-center justify-between mb-4">
        <span class="text-white/70 text-sm">Set Temperature</span>
        <span class="text-white text-lg font-bold">{{ targetTemp }}°C</span>
      </div>
      <input
        type="range"
        :value="targetTemp"
        @input="handleSliderChange($event)"
        min="16"
        max="30"
        step="0.5"
        class="w-full h-3 bg-gradient-to-r from-blue-500 via-purple-500 to-red-500 rounded-lg appearance-none cursor-pointer accent-transparent"
        style="background: linear-gradient(to right, #3b82f6 0%, #a855f7 50%, #ef4444 100%)"
      />
      <div class="flex justify-between text-xs text-white/50 mt-2">
        <span>16°C</span>
        <span>23°C</span>
        <span>30°C</span>
      </div>
    </div>
    
    <!-- Mode Selection -->
    <div class="mt-6 flex gap-3">
      <button
        v-for="mode in modes"
        :key="mode"
        @click="selectedMode = mode"
        class="flex-1 px-4 py-3 rounded-xl text-sm font-medium transition"
        :class="selectedMode === mode
          ? 'bg-purple-600 text-white shadow-lg shadow-purple-600/50'
          : 'bg-white/5 text-white/70 hover:bg-white/10'"
      >
        {{ mode }}
      </button>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'

const props = defineProps<{
  temperature: number
  targetTemp: number
  humidity: number
}>()

const emit = defineEmits<{
  update: [data: { temperature?: number }]
}>()

const selectedMode = ref<'Cool' | 'Heat' | 'Auto'>('Auto')

const adjustTemp = (delta: number) => {
  const newTemp = Math.max(16, Math.min(30, props.targetTemp + delta))
  emit('update', { temperature: newTemp })
}

const updateTargetTemp = (temp: number) => {
  emit('update', { temperature: temp })
}

const handleSliderChange = (event: Event) => {
  const target = event.target as HTMLInputElement
  updateTargetTemp(+target.value)
}

const modes = ['Cool', 'Heat', 'Auto'] as const
</script>


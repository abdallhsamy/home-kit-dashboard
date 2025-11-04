<template>
  <div class="backdrop-blur-sm bg-white/10 border border-white/20 rounded-2xl p-6">
    <div class="flex items-center justify-between mb-6">
      <h2 class="text-2xl font-bold text-white">💧 Irrigation System</h2>
      <button class="px-4 py-2 bg-white/10 hover:bg-white/20 rounded-lg text-white text-sm transition">
        Schedule
      </button>
    </div>
    
    <!-- Zones -->
    <div class="space-y-4">
      <div
        v-for="zone in zones"
        :key="zone.id"
        class="bg-white/5 rounded-xl p-4 border border-white/10"
      >
        <div class="flex items-center justify-between mb-4">
          <div class="flex items-center gap-3">
            <div class="text-2xl">{{ zone.icon }}</div>
            <div>
              <div class="text-white font-medium">{{ zone.name }}</div>
              <div class="text-white/50 text-xs">{{ zone.location }}</div>
            </div>
          </div>
          <div
            class="w-3 h-3 rounded-full"
            :class="zone.isActive ? 'bg-blue-400 shadow-lg shadow-blue-400/50 animate-pulse' : 'bg-gray-500'"
          ></div>
        </div>
        
        <!-- Zone Info -->
        <div class="grid grid-cols-2 gap-3 mb-4 text-xs">
          <div>
            <div class="text-white/60 mb-1">Duration</div>
            <div class="text-white font-medium">{{ zone.duration }} min</div>
          </div>
          <div>
            <div class="text-white/60 mb-1">Next Run</div>
            <div class="text-white font-medium">{{ zone.nextRun }}</div>
          </div>
        </div>
        
        <!-- Water Level -->
        <div class="mb-4">
          <div class="flex items-center justify-between mb-2">
            <span class="text-white/70 text-xs">Moisture Level</span>
            <span class="text-white text-xs font-medium">{{ zone.moistureLevel }}%</span>
          </div>
          <div class="h-2 bg-gray-700 rounded-full overflow-hidden">
            <div
              class="h-full rounded-full transition-all"
              :class="zone.moistureLevel > 60 ? 'bg-blue-500' : zone.moistureLevel > 30 ? 'bg-yellow-500' : 'bg-red-500'"
              :style="{ width: `${zone.moistureLevel}%` }"
            ></div>
          </div>
        </div>
        
        <!-- Controls -->
        <div class="flex gap-2">
          <button
            v-if="!zone.isActive"
            @click="$emit('start', zone.id)"
            class="flex-1 px-4 py-2 bg-blue-600 hover:bg-blue-700 rounded-lg text-white text-sm font-medium transition"
          >
            Start Watering
          </button>
          <button
            v-else
            @click="$emit('stop', zone.id)"
            class="flex-1 px-4 py-2 bg-red-600 hover:bg-red-700 rounded-lg text-white text-sm font-medium transition"
          >
            Stop Watering
          </button>
          <button
            @click="$emit('schedule', zone.id)"
            class="px-4 py-2 bg-white/10 hover:bg-white/20 rounded-lg text-white text-sm transition"
          >
            ⏰
          </button>
        </div>
      </div>
    </div>
    
    <!-- Water Usage Summary -->
    <div class="mt-6 bg-gradient-to-r from-blue-500/20 to-cyan-500/20 rounded-xl p-4 border border-blue-500/30">
      <div class="flex items-center justify-between">
        <div>
          <div class="text-white/70 text-xs mb-1">Water Usage Today</div>
          <div class="text-white font-bold text-xl">{{ totalWaterUsage }} gallons</div>
        </div>
        <div class="text-3xl">💧</div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { computed } from 'vue'

const props = defineProps<{
  zones: Array<{
    id: number
    name: string
    location: string
    icon: string
    isActive: boolean
    duration: number
    nextRun: string
    moistureLevel: number
    waterUsage: number
  }>
}>()

const emit = defineEmits<{
  start: [id: number]
  stop: [id: number]
  schedule: [id: number]
}>()

const totalWaterUsage = computed(() => {
  return props.zones.reduce((sum, zone) => sum + zone.waterUsage, 0)
})
</script>


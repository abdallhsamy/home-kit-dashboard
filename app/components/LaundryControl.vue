<template>
  <div class="backdrop-blur-sm bg-white/10 border border-white/20 rounded-2xl p-6">
    <h2 class="text-2xl font-bold text-white mb-6">🧺 Laundry</h2>
    
    <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
      <!-- Washer -->
      <div class="bg-white/5 rounded-xl p-4 border border-white/10">
        <div class="flex items-center justify-between mb-4">
          <div class="flex items-center gap-3">
            <div class="text-3xl">{{ washer.icon }}</div>
            <div>
              <div class="text-white font-medium">{{ washer.name }}</div>
              <div class="text-white/50 text-xs">{{ washer.status }}</div>
            </div>
          </div>
          <div
            class="w-3 h-3 rounded-full"
            :class="washer.isRunning ? 'bg-blue-400 shadow-lg shadow-blue-400/50 animate-pulse' : 'bg-gray-500'"
          ></div>
        </div>
        
        <div v-if="washer.isRunning" class="space-y-3">
          <div>
            <div class="flex items-center justify-between mb-2">
              <span class="text-white/70 text-sm">Progress</span>
              <span class="text-white text-sm font-medium">{{ washer.progress }}%</span>
            </div>
            <div class="h-2 bg-gray-700 rounded-full overflow-hidden">
              <div
                class="h-full bg-gradient-to-r from-blue-500 to-cyan-500 rounded-full transition-all duration-500"
                :style="{ width: `${washer.progress}%` }"
              ></div>
            </div>
          </div>
          
          <div class="grid grid-cols-2 gap-3 text-xs">
            <div>
              <div class="text-white/60 mb-1">Time Remaining</div>
              <div class="text-white font-medium">{{ washer.timeRemaining }}</div>
            </div>
            <div>
              <div class="text-white/60 mb-1">Cycle</div>
              <div class="text-white font-medium">{{ washer.cycle }}</div>
            </div>
          </div>
          
          <button
            @click="$emit('stop', 'washer')"
            class="w-full px-4 py-2 bg-red-600 hover:bg-red-700 rounded-lg text-white text-sm font-medium transition"
          >
            Stop
          </button>
        </div>
        
        <button
          v-else
          @click="$emit('start', 'washer')"
          class="w-full px-4 py-2 bg-blue-600 hover:bg-blue-700 rounded-lg text-white text-sm font-medium transition"
        >
          Start Washer
        </button>
      </div>
      
      <!-- Dryer -->
      <div class="bg-white/5 rounded-xl p-4 border border-white/10">
        <div class="flex items-center justify-between mb-4">
          <div class="flex items-center gap-3">
            <div class="text-3xl">{{ dryer.icon }}</div>
            <div>
              <div class="text-white font-medium">{{ dryer.name }}</div>
              <div class="text-white/50 text-xs">{{ dryer.status }}</div>
            </div>
          </div>
          <div
            class="w-3 h-3 rounded-full"
            :class="dryer.isRunning ? 'bg-orange-400 shadow-lg shadow-orange-400/50 animate-pulse' : 'bg-gray-500'"
          ></div>
        </div>
        
        <div v-if="dryer.isRunning" class="space-y-3">
          <div>
            <div class="flex items-center justify-between mb-2">
              <span class="text-white/70 text-sm">Progress</span>
              <span class="text-white text-sm font-medium">{{ dryer.progress }}%</span>
            </div>
            <div class="h-2 bg-gray-700 rounded-full overflow-hidden">
              <div
                class="h-full bg-gradient-to-r from-orange-500 to-red-500 rounded-full transition-all duration-500"
                :style="{ width: `${dryer.progress}%` }"
              ></div>
            </div>
          </div>
          
          <div class="grid grid-cols-2 gap-3 text-xs">
            <div>
              <div class="text-white/60 mb-1">Time Remaining</div>
              <div class="text-white font-medium">{{ dryer.timeRemaining }}</div>
            </div>
            <div>
              <div class="text-white/60 mb-1">Temperature</div>
              <div class="text-white font-medium">{{ dryer.temperature }}</div>
            </div>
          </div>
          
          <button
            @click="$emit('stop', 'dryer')"
            class="w-full px-4 py-2 bg-red-600 hover:bg-red-700 rounded-lg text-white text-sm font-medium transition"
          >
            Stop
          </button>
        </div>
        
        <button
          v-else
          @click="$emit('start', 'dryer')"
          class="w-full px-4 py-2 bg-orange-600 hover:bg-orange-700 rounded-lg text-white text-sm font-medium transition"
        >
          Start Dryer
        </button>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
defineProps<{
  washer: {
    name: string
    icon: string
    status: string
    isRunning: boolean
    progress: number
    timeRemaining: string
    cycle: string
  }
  dryer: {
    name: string
    icon: string
    status: string
    isRunning: boolean
    progress: number
    timeRemaining: string
    temperature: string
  }
}>()

defineEmits<{
  start: [type: 'washer' | 'dryer']
  stop: [type: 'washer' | 'dryer']
}>()
</script>


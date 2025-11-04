<template>
  <div class="backdrop-blur-sm bg-white/10 border border-white/20 rounded-2xl p-6">
    <h2 class="text-2xl font-bold text-white mb-6">⚡ Energy Usage</h2>
    
    <!-- Chart Area -->
    <div class="mb-6 bg-white/5 rounded-xl p-4 border border-white/10">
      <!-- Chart Container -->
      <div class="relative h-48 mb-8">
        <!-- Grid Lines -->
        <div class="absolute inset-0 flex flex-col justify-between">
          <div class="border-t border-white/10"></div>
          <div class="border-t border-white/10"></div>
          <div class="border-t border-white/10"></div>
          <div class="border-t border-white/10"></div>
        </div>
        
        <!-- Y-axis labels -->
        <div class="absolute left-0 top-0 bottom-0 flex flex-col justify-between text-xs text-white/40 w-10 pr-2">
          <span class="text-right">{{ maxUsage.toFixed(1) }}</span>
          <span class="text-right">{{ (maxUsage * 0.75).toFixed(1) }}</span>
          <span class="text-right">{{ (maxUsage * 0.5).toFixed(1) }}</span>
          <span class="text-right">{{ (maxUsage * 0.25).toFixed(1) }}</span>
          <span class="text-right">0</span>
        </div>
        
        <!-- Chart bars container -->
        <div class="ml-12 h-full flex items-end justify-between gap-2">
          <div
            v-for="(data, index) in usage"
            :key="index"
            class="flex-1 h-full flex flex-col items-center justify-end relative group"
          >
            <!-- Bar -->
            <div
              class="w-full rounded-t-lg transition-all duration-300 hover:opacity-90 cursor-pointer relative shadow-lg"
              :class="getBarColor(data.usage)"
              :style="{ 
                height: `${Math.max((data.usage / maxUsage) * 100, 3)}%`,
                minHeight: '6px'
              }"
            >
              <!-- Tooltip on hover -->
              <div class="absolute bottom-full left-1/2 transform -translate-x-1/2 mb-2 px-3 py-1.5 bg-gray-900 text-white text-xs rounded-lg shadow-xl opacity-0 group-hover:opacity-100 transition-opacity whitespace-nowrap pointer-events-none z-20 border border-white/20">
                <div class="font-semibold">{{ data.usage }} kWh</div>
                <div class="text-white/70 text-xs mt-0.5">{{ data.hour }}</div>
                <div class="absolute top-full left-1/2 transform -translate-x-1/2 -mt-1">
                  <div class="w-2 h-2 bg-gray-900 rotate-45 border-r border-b border-white/20"></div>
                </div>
              </div>
            </div>
            
            <!-- Hour label -->
            <div class="text-white/50 text-xs mt-2 font-medium">{{ data.hour }}</div>
          </div>
        </div>
      </div>
      
      <!-- X-axis label -->
      <div class="text-center text-white/40 text-xs font-medium">Time (24 hours)</div>
    </div>
    
    <!-- Stats -->
    <div class="grid grid-cols-2 gap-4">
      <div class="bg-white/5 rounded-lg p-3 border border-white/10 hover:bg-white/10 transition">
        <div class="text-white/60 text-xs mb-1">Today</div>
        <div class="text-white font-bold text-lg">{{ totalToday }} kWh</div>
      </div>
      <div class="bg-white/5 rounded-lg p-3 border border-white/10 hover:bg-white/10 transition">
        <div class="text-white/60 text-xs mb-1">This Month</div>
        <div class="text-white font-bold text-lg">{{ monthlyUsage }} kWh</div>
      </div>
    </div>
    
    <!-- Cost Estimate -->
    <div class="mt-4 bg-gradient-to-r from-purple-500/20 to-pink-500/20 rounded-lg p-4 border border-purple-500/30">
      <div class="text-white/70 text-sm mb-1">Estimated Cost</div>
      <div class="text-white font-bold text-xl">${{ estimatedCost.toFixed(2) }}</div>
      <div class="text-white/50 text-xs mt-1">Based on current usage</div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { computed } from 'vue'

const props = defineProps<{
  usage: Array<{ hour: string; usage: number }>
}>()

const maxUsage = computed(() => {
  return Math.max(...props.usage.map(u => u.usage), 1)
})

const totalToday = computed(() => {
  return props.usage.reduce((sum, u) => sum + u.usage, 0).toFixed(1)
})

const monthlyUsage = computed(() => {
  return (parseFloat(totalToday.value) * 30).toFixed(0)
})

const estimatedCost = computed(() => {
  return parseFloat(totalToday.value) * 3.6 // Assuming $0.36 per kWh
})

const getBarColor = (usage: number) => {
  const percentage = (usage / maxUsage.value) * 100
  if (percentage > 75) {
    return 'bg-gradient-to-t from-red-500 to-orange-500'
  } else if (percentage > 50) {
    return 'bg-gradient-to-t from-orange-500 to-yellow-500'
  } else if (percentage > 25) {
    return 'bg-gradient-to-t from-purple-500 to-pink-500'
  } else {
    return 'bg-gradient-to-t from-blue-500 to-cyan-500'
  }
}
</script>

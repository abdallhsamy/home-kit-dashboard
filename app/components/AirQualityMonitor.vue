<template>
  <div class="backdrop-blur-sm bg-white/10 border border-white/20 rounded-2xl p-6">
    <h2 class="text-2xl font-bold text-white mb-6">🌬️ Air Quality</h2>
    
    <!-- Main AQI Display -->
    <div class="mb-6">
      <div class="flex items-center justify-between mb-4">
        <span class="text-white/70 text-sm">Air Quality Index</span>
        <div
          class="px-3 py-1 rounded-full text-xs font-medium"
          :class="getAQIColor(airQuality.aqi).bg"
        >
          {{ getAQILabel(airQuality.aqi) }}
        </div>
      </div>
      <div class="relative">
        <div class="h-4 bg-gray-700 rounded-full overflow-hidden">
          <div
            class="h-full rounded-full transition-all duration-500"
            :class="getAQIColor(airQuality.aqi).gradient"
            :style="{ width: `${(airQuality.aqi / 300) * 100}%` }"
          ></div>
        </div>
        <div class="flex justify-between text-xs text-white/50 mt-2">
          <span>0</span>
          <span>50</span>
          <span>100</span>
          <span>150</span>
          <span>200</span>
          <span>300+</span>
        </div>
      </div>
      <div class="text-center mt-4">
        <div class="text-4xl font-bold text-white mb-1">{{ airQuality.aqi }}</div>
        <div class="text-white/60 text-sm">{{ airQuality.status }}</div>
      </div>
    </div>
    
    <!-- Metrics Grid -->
    <div class="grid grid-cols-2 gap-4">
      <div class="bg-white/5 rounded-lg p-4 border border-white/10">
        <div class="text-white/60 text-xs mb-2">PM2.5</div>
        <div class="text-white font-bold text-xl mb-1">{{ airQuality.pm25 }} µg/m³</div>
        <div class="text-xs" :class="airQuality.pm25 < 12 ? 'text-green-400' : 'text-yellow-400'">
          {{ airQuality.pm25 < 12 ? 'Good' : 'Moderate' }}
        </div>
      </div>
      
      <div class="bg-white/5 rounded-lg p-4 border border-white/10">
        <div class="text-white/60 text-xs mb-2">PM10</div>
        <div class="text-white font-bold text-xl mb-1">{{ airQuality.pm10 }} µg/m³</div>
        <div class="text-xs" :class="airQuality.pm10 < 54 ? 'text-green-400' : 'text-yellow-400'">
          {{ airQuality.pm10 < 54 ? 'Good' : 'Moderate' }}
        </div>
      </div>
      
      <div class="bg-white/5 rounded-lg p-4 border border-white/10">
        <div class="text-white/60 text-xs mb-2">CO2</div>
        <div class="text-white font-bold text-xl mb-1">{{ airQuality.co2 }} ppm</div>
        <div class="text-xs" :class="airQuality.co2 < 1000 ? 'text-green-400' : 'text-orange-400'">
          {{ airQuality.co2 < 1000 ? 'Good' : 'High' }}
        </div>
      </div>
      
      <div class="bg-white/5 rounded-lg p-4 border border-white/10">
        <div class="text-white/60 text-xs mb-2">VOC</div>
        <div class="text-white font-bold text-xl mb-1">{{ airQuality.voc }} ppb</div>
        <div class="text-xs text-green-400">Good</div>
      </div>
    </div>
    
    <!-- Recommendations -->
    <div v-if="airQuality.aqi > 100" class="mt-4 bg-orange-500/20 border border-orange-500/30 rounded-lg p-3">
      <div class="text-orange-300 text-sm font-medium mb-1">⚠️ Recommendation</div>
      <div class="text-orange-200 text-xs">{{ airQuality.recommendation }}</div>
    </div>
  </div>
</template>

<script setup lang="ts">
defineProps<{
  airQuality: {
    aqi: number
    status: string
    pm25: number
    pm10: number
    co2: number
    voc: number
    recommendation?: string
  }
}>()

const getAQIColor = (aqi: number) => {
  if (aqi <= 50) {
    return { bg: 'bg-green-500/20 text-green-300', gradient: 'bg-gradient-to-r from-green-500 to-emerald-500' }
  } else if (aqi <= 100) {
    return { bg: 'bg-yellow-500/20 text-yellow-300', gradient: 'bg-gradient-to-r from-yellow-500 to-orange-500' }
  } else if (aqi <= 150) {
    return { bg: 'bg-orange-500/20 text-orange-300', gradient: 'bg-gradient-to-r from-orange-500 to-red-500' }
  } else {
    return { bg: 'bg-red-500/20 text-red-300', gradient: 'bg-gradient-to-r from-red-500 to-purple-600' }
  }
}

const getAQILabel = (aqi: number) => {
  if (aqi <= 50) return 'Good'
  if (aqi <= 100) return 'Moderate'
  if (aqi <= 150) return 'Unhealthy for Sensitive'
  if (aqi <= 200) return 'Unhealthy'
  return 'Very Unhealthy'
}
</script>


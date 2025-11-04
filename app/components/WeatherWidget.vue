<template>
  <div class="backdrop-blur-sm bg-white/10 border border-white/20 rounded-2xl p-6">
    <div class="flex items-center justify-between mb-4">
      <h2 class="text-xl font-bold text-white">🌤️ Weather</h2>
      <span class="text-white/60 text-sm">{{ location }}</span>
    </div>
    
    <!-- Current Weather -->
    <div class="text-center mb-6">
      <div class="text-6xl mb-2">{{ weather.icon }}</div>
      <div class="text-4xl font-bold text-white mb-1">{{ weather.temperature }}°C</div>
      <div class="text-white/70 text-sm">{{ weather.condition }}</div>
      <div class="flex items-center justify-center gap-4 mt-3 text-xs text-white/60">
        <span>Feels like {{ weather.feelsLike }}°C</span>
        <span>•</span>
        <span>Humidity {{ weather.humidity }}%</span>
      </div>
    </div>
    
    <!-- Forecast -->
    <div class="grid grid-cols-4 gap-2">
      <div
        v-for="(forecast, index) in forecasts"
        :key="index"
        class="bg-white/5 rounded-lg p-2 text-center border border-white/10"
      >
        <div class="text-xs text-white/60 mb-1">{{ forecast.time }}</div>
        <div class="text-2xl mb-1">{{ forecast.icon }}</div>
        <div class="text-white text-sm font-medium">{{ forecast.temp }}°</div>
      </div>
    </div>
    
    <!-- Weather Details -->
    <div class="mt-4 grid grid-cols-2 gap-3">
      <div class="bg-white/5 rounded-lg p-3 border border-white/10">
        <div class="text-white/60 text-xs mb-1">Wind Speed</div>
        <div class="text-white font-medium">{{ weather.windSpeed }} km/h</div>
      </div>
      <div class="bg-white/5 rounded-lg p-3 border border-white/10">
        <div class="text-white/60 text-xs mb-1">UV Index</div>
        <div class="text-white font-medium">{{ weather.uvIndex }}</div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
defineProps<{
  weather: {
    temperature: number
    feelsLike: number
    condition: string
    icon: string
    humidity: number
    windSpeed: number
    uvIndex: number
  }
  location: string
  forecasts: Array<{
    time: string
    icon: string
    temp: number
  }>
}>()
</script>


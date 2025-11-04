<template>
  <div class="relative group">
    <div class="absolute inset-0 bg-gradient-to-br opacity-0 group-hover:opacity-100 transition-opacity duration-300 rounded-2xl blur-xl" :class="color"></div>
    <div class="relative backdrop-blur-sm bg-white/10 border border-white/20 rounded-2xl p-6 hover:bg-white/15 transition-all duration-300">
      <div class="flex items-center justify-between mb-4">
        <div class="text-4xl">{{ icon }}</div>
        <div class="text-white/60 text-sm">
          <span v-if="trend === 'up'">↗</span>
          <span v-else-if="trend === 'down'">↘</span>
          <span v-else>→</span>
        </div>
      </div>
      <div class="text-white/60 text-sm mb-1">{{ title }}</div>
      <div class="text-3xl font-bold text-white">{{ value }}</div>
    </div>
  </div>
</template>

<script setup lang="ts">
defineProps<{
  title: string
  value: string
  icon: string
  trend: 'up' | 'down' | 'stable'
  color: string
}>()
</script>


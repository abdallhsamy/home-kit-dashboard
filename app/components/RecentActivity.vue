<template>
  <div class="backdrop-blur-sm bg-white/10 border border-white/20 rounded-2xl p-6">
    <h2 class="text-2xl font-bold text-white mb-6">📋 Recent Activity</h2>
    
    <div class="space-y-4">
      <div
        v-for="(activity, index) in activities"
        :key="index"
        class="flex items-start gap-3 p-3 bg-white/5 rounded-lg border border-white/10 hover:bg-white/10 transition"
      >
        <div class="text-2xl">{{ activity.icon }}</div>
        <div class="flex-1 min-w-0">
          <div class="text-white text-sm">{{ activity.action }}</div>
          <div class="text-white/50 text-xs mt-1">{{ activity.time }}</div>
        </div>
      </div>
    </div>
    
    <button class="w-full mt-4 px-4 py-2 bg-white/5 hover:bg-white/10 rounded-lg text-white/70 text-sm transition">
      View All Activity →
    </button>
  </div>
</template>

<script setup lang="ts">
defineProps<{
  activities: Array<{
    time: string
    action: string
    icon: string
  }>
}>()
</script>


<template>
  <div class="backdrop-blur-sm bg-white/10 border border-white/20 rounded-2xl p-6">
    <div class="flex items-center justify-between mb-6">
      <h2 class="text-2xl font-bold text-white">📅 Calendar & Schedule</h2>
      <button class="px-4 py-2 bg-white/10 hover:bg-white/20 rounded-lg text-white text-sm transition">
        + Add Event
      </button>
    </div>
    
    <!-- Today's Schedule -->
    <div class="mb-6">
      <h3 class="text-white/70 text-sm font-medium mb-3">Today's Schedule</h3>
      <div class="space-y-2">
        <div
          v-for="event in todayEvents"
          :key="event.id"
          class="bg-white/5 rounded-lg p-3 border border-white/10 flex items-center gap-3 hover:bg-white/10 transition"
        >
          <div class="w-1 h-12 rounded-full" :class="event.color"></div>
          <div class="flex-1 min-w-0">
            <div class="text-white font-medium text-sm">{{ event.title }}</div>
            <div class="text-white/60 text-xs">{{ event.time }}</div>
            <div v-if="event.location" class="text-white/50 text-xs mt-1">📍 {{ event.location }}</div>
          </div>
          <div class="text-white/40 text-xs">{{ event.timeRemaining }}</div>
        </div>
        <div v-if="todayEvents.length === 0" class="text-center py-4 text-white/50 text-sm">
          No events scheduled for today
        </div>
      </div>
    </div>
    
    <!-- Upcoming Events -->
    <div>
      <h3 class="text-white/70 text-sm font-medium mb-3">Upcoming</h3>
      <div class="space-y-2">
        <div
          v-for="event in upcomingEvents"
          :key="event.id"
          class="bg-white/5 rounded-lg p-3 border border-white/10 flex items-center gap-3"
        >
          <div class="text-center min-w-[60px]">
            <div class="text-white/60 text-xs">{{ event.date }}</div>
            <div class="text-white font-bold text-lg">{{ event.day }}</div>
          </div>
          <div class="flex-1 min-w-0">
            <div class="text-white font-medium text-sm">{{ event.title }}</div>
            <div class="text-white/60 text-xs">{{ event.time }}</div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
defineProps<{
  todayEvents: Array<{
    id: number
    title: string
    time: string
    location?: string
    timeRemaining: string
    color: string
  }>
  upcomingEvents: Array<{
    id: number
    title: string
    time: string
    date: string
    day: string
  }>
}>()
</script>


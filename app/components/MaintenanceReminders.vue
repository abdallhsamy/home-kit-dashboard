<template>
  <div class="backdrop-blur-sm bg-white/10 border border-white/20 rounded-2xl p-6">
    <div class="flex items-center justify-between mb-6">
      <h2 class="text-2xl font-bold text-white">🔧 Maintenance</h2>
      <button class="px-4 py-2 bg-white/10 hover:bg-white/20 rounded-lg text-white text-sm transition">
        + Add Reminder
      </button>
    </div>
    
    <!-- Upcoming Maintenance -->
    <div class="mb-6">
      <h3 class="text-white/70 text-sm font-medium mb-3">Upcoming</h3>
      <div class="space-y-2">
        <div
          v-for="item in upcomingItems"
          :key="item.id"
          class="bg-white/5 rounded-lg p-3 border border-white/10 hover:bg-white/10 transition"
        >
          <div class="flex items-start justify-between">
            <div class="flex items-center gap-3 flex-1">
              <div class="text-2xl">{{ item.icon }}</div>
              <div class="flex-1 min-w-0">
                <div class="text-white font-medium text-sm">{{ item.title }}</div>
                <div class="text-white/60 text-xs mt-1">{{ item.description }}</div>
                <div class="flex items-center gap-3 mt-2">
                  <span class="text-white/50 text-xs">📍 {{ item.location }}</span>
                  <span class="text-white/50 text-xs">⏰ {{ item.dueDate }}</span>
                </div>
              </div>
            </div>
            <div
              class="px-2 py-1 rounded text-xs font-medium"
              :class="item.urgency === 'high' ? 'bg-red-500/20 text-red-300' : item.urgency === 'medium' ? 'bg-yellow-500/20 text-yellow-300' : 'bg-blue-500/20 text-blue-300'"
            >
              {{ item.urgency }}
            </div>
          </div>
          <div class="mt-3 flex gap-2">
            <button
              @click="$emit('complete', item.id)"
              class="flex-1 px-3 py-1.5 bg-green-600 hover:bg-green-700 rounded-lg text-white text-xs font-medium transition"
            >
              Mark Complete
            </button>
            <button
              @click="$emit('snooze', item.id)"
              class="px-3 py-1.5 bg-white/10 hover:bg-white/20 rounded-lg text-white text-xs transition"
            >
              Snooze
            </button>
          </div>
        </div>
      </div>
    </div>
    
    <!-- Completed Items -->
    <div>
      <h3 class="text-white/70 text-sm font-medium mb-3">Recent Completions</h3>
      <div class="space-y-2">
        <div
          v-for="item in completedItems"
          :key="item.id"
          class="bg-white/5 rounded-lg p-3 border border-white/10 opacity-60"
        >
          <div class="flex items-center gap-3">
            <div class="text-xl">✅</div>
            <div class="flex-1">
              <div class="text-white text-sm line-through">{{ item.title }}</div>
              <div class="text-white/50 text-xs">Completed {{ item.completedDate }}</div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
defineProps<{
  upcomingItems: Array<{
    id: number
    title: string
    description: string
    icon: string
    location: string
    dueDate: string
    urgency: 'low' | 'medium' | 'high'
  }>
  completedItems: Array<{
    id: number
    title: string
    completedDate: string
  }>
}>()

defineEmits<{
  complete: [id: number]
  snooze: [id: number]
}>()
</script>


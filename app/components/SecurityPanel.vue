<template>
  <div class="backdrop-blur-sm bg-white/10 border border-white/20 rounded-2xl p-6">
    <div class="flex items-center justify-between mb-6">
      <h2 class="text-2xl font-bold text-white">🔒 Security</h2>
      <div class="flex items-center gap-2">
        <div
          class="w-3 h-3 rounded-full"
          :class="alarmStatus === 'armed' ? 'bg-green-400 shadow-lg shadow-green-400/50 animate-pulse' : 'bg-gray-600'"
        ></div>
        <span class="text-white/70 text-sm">{{ alarmStatus === 'armed' ? 'Armed' : 'Disarmed' }}</span>
      </div>
    </div>
    
    <!-- Alarm Toggle -->
    <div class="mb-6 bg-white/5 rounded-xl p-4 border border-white/10">
      <div class="flex items-center justify-between">
        <span class="text-white font-medium">Alarm System</span>
        <label class="relative inline-flex items-center cursor-pointer">
          <input
            type="checkbox"
            :checked="alarmStatus === 'armed'"
            @change="$emit('toggle', 'alarm', 0)"
            class="sr-only peer"
          />
          <div class="w-11 h-6 bg-gray-700 peer-focus:outline-none rounded-full peer peer-checked:after:translate-x-full peer-checked:after:border-white after:content-[''] after:absolute after:top-[2px] after:left-[2px] after:bg-white after:rounded-full after:h-5 after:w-5 after:transition-all peer-checked:bg-red-600"></div>
        </label>
      </div>
    </div>
    
    <!-- Doors -->
    <div class="mb-4">
      <h3 class="text-white/70 text-sm font-medium mb-3">Doors</h3>
      <div class="space-y-2">
        <div
          v-for="door in doors"
          :key="door.id"
          class="bg-white/5 rounded-lg p-3 border border-white/10 flex items-center justify-between"
        >
          <div class="flex items-center gap-3">
            <span class="text-xl">{{ door.isLocked ? '🔒' : '🔓' }}</span>
            <span class="text-white text-sm">{{ door.name }}</span>
          </div>
          <button
            @click="$emit('toggle', 'door', door.id)"
            class="px-3 py-1 text-xs rounded-lg transition"
            :class="door.isLocked
              ? 'bg-red-500/20 text-red-300 hover:bg-red-500/30'
              : 'bg-green-500/20 text-green-300 hover:bg-green-500/30'"
          >
            {{ door.isLocked ? 'Locked' : 'Unlocked' }}
          </button>
        </div>
      </div>
    </div>
    
    <!-- Windows -->
    <div>
      <h3 class="text-white/70 text-sm font-medium mb-3">Windows</h3>
      <div class="space-y-2">
        <div
          v-for="window in windows"
          :key="window.id"
          class="bg-white/5 rounded-lg p-3 border border-white/10 flex items-center justify-between"
        >
          <div class="flex items-center gap-3">
            <span class="text-xl">{{ window.isClosed ? '🪟' : '🪟' }}</span>
            <span class="text-white text-sm">{{ window.name }}</span>
          </div>
          <button
            @click="$emit('toggle', 'window', window.id)"
            class="px-3 py-1 text-xs rounded-lg transition"
            :class="window.isClosed
              ? 'bg-blue-500/20 text-blue-300 hover:bg-blue-500/30'
              : 'bg-orange-500/20 text-orange-300 hover:bg-orange-500/30'"
          >
            {{ window.isClosed ? 'Closed' : 'Open' }}
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
defineProps<{
  doors: Array<{ id: number; name: string; isLocked: boolean }>
  windows: Array<{ id: number; name: string; isClosed: boolean }>
  alarmStatus: 'armed' | 'disarmed'
}>()

defineEmits<{
  toggle: [type: 'door' | 'window' | 'alarm', id: number]
}>()
</script>


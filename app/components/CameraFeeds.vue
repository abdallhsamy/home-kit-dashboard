<template>
  <div class="backdrop-blur-sm bg-white/10 border border-white/20 rounded-2xl p-6">
    <div class="flex items-center justify-between mb-6">
      <h2 class="text-2xl font-bold text-white">📹 Cameras</h2>
      <button class="text-white/60 hover:text-white transition text-sm">
        View All →
      </button>
    </div>
    
    <div class="grid grid-cols-2 gap-4">
      <div
        v-for="camera in cameras"
        :key="camera.id"
        class="relative group cursor-pointer"
        @click="$emit('select', camera.id)"
      >
        <div class="aspect-video bg-gradient-to-br from-gray-800 to-gray-900 rounded-xl overflow-hidden border border-white/10 relative">
          <!-- Camera Feed Placeholder -->
          <div class="absolute inset-0 flex items-center justify-center">
            <div class="text-center">
              <div class="text-4xl mb-2 opacity-50">{{ camera.icon }}</div>
              <div class="text-white/40 text-xs">{{ camera.name }}</div>
            </div>
          </div>
          
          <!-- Status Indicator -->
          <div class="absolute top-2 right-2 flex items-center gap-2">
            <div
              class="w-2 h-2 rounded-full"
              :class="camera.isOnline ? 'bg-green-400 shadow-lg shadow-green-400/50' : 'bg-gray-500'"
            ></div>
            <span class="text-xs text-white/70 bg-black/50 px-2 py-1 rounded">
              {{ camera.isRecording ? '● REC' : 'LIVE' }}
            </span>
          </div>
          
          <!-- Overlay on Hover -->
          <div class="absolute inset-0 bg-black/50 opacity-0 group-hover:opacity-100 transition-opacity flex items-center justify-center">
            <button class="px-4 py-2 bg-white/20 backdrop-blur-sm rounded-lg text-white text-sm">
              View Fullscreen
            </button>
          </div>
        </div>
        <div class="mt-2 text-white/70 text-sm text-center">{{ camera.name }}</div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
defineProps<{
  cameras: Array<{
    id: number
    name: string
    icon: string
    isOnline: boolean
    isRecording: boolean
  }>
}>()

defineEmits<{
  select: [id: number]
}>()
</script>


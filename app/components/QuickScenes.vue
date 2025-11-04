<template>
  <div class="backdrop-blur-sm bg-white/10 border border-white/20 rounded-2xl p-6">
    <h2 class="text-2xl font-bold text-white mb-6">✨ Quick Scenes</h2>
    
    <div class="grid grid-cols-2 gap-3">
      <button
        v-for="scene in scenes"
        :key="scene.id"
        @click="$emit('activate', scene.id)"
        class="relative group p-4 rounded-xl border transition-all duration-300 hover:scale-105"
        :class="scene.active
          ? 'bg-gradient-to-br from-purple-600 to-pink-600 border-purple-400 shadow-lg shadow-purple-600/50'
          : 'bg-white/5 border-white/10 hover:bg-white/10'"
      >
        <div class="text-3xl mb-2">{{ scene.icon }}</div>
        <div
          class="text-sm font-medium"
          :class="scene.active ? 'text-white' : 'text-white/70'"
        >
          {{ scene.name }}
        </div>
        <div
          v-if="scene.active"
          class="absolute top-2 right-2 w-2 h-2 bg-white rounded-full animate-pulse"
        ></div>
      </button>
    </div>
  </div>
</template>

<script setup lang="ts">
defineProps<{
  scenes: Array<{
    id: number
    name: string
    icon: string
    active: boolean
  }>
}>()

defineEmits<{
  activate: [id: number]
}>()
</script>


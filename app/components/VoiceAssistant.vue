<template>
  <div class="backdrop-blur-sm bg-white/10 border border-white/20 rounded-2xl p-6">
    <h2 class="text-2xl font-bold text-white mb-6">🎤 Voice Assistant</h2>
    
    <!-- Status -->
    <div class="mb-6 bg-white/5 rounded-xl p-4 border border-white/10">
      <div class="flex items-center justify-between mb-4">
        <div class="flex items-center gap-3">
          <div class="text-3xl">{{ assistant.icon }}</div>
          <div>
            <div class="text-white font-medium">{{ assistant.name }}</div>
            <div class="text-white/60 text-xs">{{ assistant.status }}</div>
          </div>
        </div>
        <div
          class="w-3 h-3 rounded-full"
          :class="assistant.isListening ? 'bg-green-400 shadow-lg shadow-green-400/50 animate-pulse' : 'bg-gray-500'"
        ></div>
      </div>
      
      <!-- Voice Command Button -->
      <button
        @click="toggleListening"
        class="w-full py-4 rounded-xl font-medium transition-all duration-300"
        :class="assistant.isListening
          ? 'bg-gradient-to-r from-purple-600 to-pink-600 text-white shadow-lg shadow-purple-600/50 animate-pulse'
          : 'bg-white/10 text-white hover:bg-white/20'"
      >
        {{ assistant.isListening ? '🎤 Listening...' : '🎤 Tap to Speak' }}
      </button>
    </div>
    
    <!-- Recent Commands -->
    <div class="space-y-2">
      <div class="text-white/70 text-sm font-medium mb-3">Recent Commands</div>
      <div
        v-for="(command, index) in recentCommands"
        :key="index"
        class="bg-white/5 rounded-lg p-3 border border-white/10"
      >
        <div class="text-white text-sm mb-1">"{{ command.text }}"</div>
        <div class="text-white/50 text-xs">{{ command.time }}</div>
      </div>
      <div v-if="recentCommands.length === 0" class="text-center py-4 text-white/50 text-sm">
        No recent commands
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'

const props = defineProps<{
  assistant: {
    name: string
    icon: string
    status: string
    isListening: boolean
  }
  recentCommands: Array<{
    text: string
    time: string
  }>
}>()

const emit = defineEmits<{
  toggleListening: []
}>()

const toggleListening = () => {
  emit('toggleListening')
}
</script>


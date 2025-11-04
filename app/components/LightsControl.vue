<template>
  <div class="backdrop-blur-sm bg-white/10 border border-white/20 rounded-2xl p-6">
    <div class="flex items-center justify-between mb-6">
      <h2 class="text-2xl font-bold text-white">💡 Lights</h2>
      <button
        @click="toggleAll"
        class="px-4 py-2 bg-white/10 hover:bg-white/20 rounded-lg text-white text-sm transition"
      >
        {{ allOn ? 'Turn All Off' : 'Turn All On' }}
      </button>
    </div>
    
    <div class="space-y-4">
      <div
        v-for="light in lights"
        :key="light.id"
        class="bg-white/5 rounded-xl p-4 border border-white/10"
      >
        <div class="flex items-center justify-between mb-3">
          <div class="flex items-center gap-3">
            <div
              class="w-3 h-3 rounded-full transition-all duration-300"
              :class="light.isOn ? 'bg-yellow-400 shadow-lg shadow-yellow-400/50' : 'bg-gray-600'"
            ></div>
            <span class="text-white font-medium">{{ light.name }}</span>
          </div>
          <label class="relative inline-flex items-center cursor-pointer">
            <input
              type="checkbox"
              :checked="light.isOn"
              @change="$emit('toggle', light.id)"
              class="sr-only peer"
            />
            <div class="w-11 h-6 bg-gray-700 peer-focus:outline-none rounded-full peer peer-checked:after:translate-x-full peer-checked:after:border-white after:content-[''] after:absolute after:top-[2px] after:left-[2px] after:bg-white after:rounded-full after:h-5 after:w-5 after:transition-all peer-checked:bg-purple-600"></div>
          </label>
        </div>
        
        <div v-if="light.isOn" class="mt-3">
          <div class="flex items-center justify-between mb-2">
            <span class="text-white/70 text-sm">Brightness</span>
            <span class="text-white text-sm font-medium">{{ light.brightness }}%</span>
          </div>
          <input
            type="range"
            :value="light.brightness"
            @input="handleBrightnessChange(light.id, $event)"
            min="0"
            max="100"
            class="w-full h-2 bg-gray-700 rounded-lg appearance-none cursor-pointer accent-purple-500"
          />
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { computed } from 'vue'

const props = defineProps<{
  lights: Array<{
    id: number
    name: string
    isOn: boolean
    brightness: number
  }>
}>()

const emit = defineEmits<{
  toggle: [id: number]
  brightness: [id: number, brightness: number]
}>()

const allOn = computed(() => props.lights.every(l => l.isOn))

const toggleAll = () => {
  props.lights.forEach(light => {
    if (allOn.value) {
      if (light.isOn) emit('toggle', light.id)
    } else {
      if (!light.isOn) emit('toggle', light.id)
    }
  })
}

const handleBrightnessChange = (id: number, event: Event) => {
  const target = event.target as HTMLInputElement
  emit('brightness', id, +target.value)
}
</script>


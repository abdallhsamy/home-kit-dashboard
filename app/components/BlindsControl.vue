<template>
  <div class="backdrop-blur-sm bg-white/10 border border-white/20 rounded-2xl p-6">
    <div class="flex items-center justify-between mb-6">
      <h2 class="text-2xl font-bold text-white">🪟 Blinds & Curtains</h2>
      <button
        @click="toggleAll"
        class="px-4 py-2 bg-white/10 hover:bg-white/20 rounded-lg text-white text-sm transition"
      >
        {{ allOpen ? 'Close All' : 'Open All' }}
      </button>
    </div>
    
    <div class="space-y-4">
      <div
        v-for="blind in blinds"
        :key="blind.id"
        class="bg-white/5 rounded-xl p-4 border border-white/10"
      >
        <div class="flex items-center justify-between mb-3">
          <div class="flex items-center gap-3">
            <div class="text-2xl">{{ blind.icon }}</div>
            <div>
              <div class="text-white font-medium">{{ blind.name }}</div>
              <div class="text-white/50 text-xs">{{ blind.room }}</div>
            </div>
          </div>
          <label class="relative inline-flex items-center cursor-pointer">
            <input
              type="checkbox"
              :checked="blind.isOpen"
              @change="toggleBlind(blind.id)"
              class="sr-only peer"
            />
            <div class="w-11 h-6 bg-gray-700 peer-focus:outline-none rounded-full peer peer-checked:after:translate-x-full peer-checked:after:border-white after:content-[''] after:absolute after:top-[2px] after:left-[2px] after:bg-white after:rounded-full after:h-5 after:w-5 after:transition-all peer-checked:bg-blue-600"></div>
          </label>
        </div>
        
        <div v-if="blind.isOpen" class="mt-3">
          <div class="flex items-center justify-between mb-2">
            <span class="text-white/70 text-sm">Open Position</span>
            <span class="text-white text-sm font-medium">{{ blind.position }}%</span>
          </div>
          <input
            type="range"
            :value="blind.position"
            @input="handlePositionChange(blind.id, $event)"
            min="0"
            max="100"
            class="w-full h-2 bg-gray-700 rounded-lg appearance-none cursor-pointer accent-blue-500"
          />
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { computed } from 'vue'

const props = defineProps<{
  blinds: Array<{
    id: number
    name: string
    room: string
    icon: string
    isOpen: boolean
    position: number
  }>
}>()

const emit = defineEmits<{
  toggle: [id: number]
  updatePosition: [id: number, position: number]
}>()

const allOpen = computed(() => props.blinds.every(b => b.isOpen))

const toggleAll = () => {
  props.blinds.forEach(blind => {
    if (allOpen.value) {
      if (blind.isOpen) emit('toggle', blind.id)
    } else {
      if (!blind.isOpen) emit('toggle', blind.id)
    }
  })
}

const toggleBlind = (id: number) => {
  emit('toggle', id)
}

const updatePosition = (id: number, position: number) => {
  emit('updatePosition', id, position)
}

const handlePositionChange = (id: number, event: Event) => {
  const target = event.target as HTMLInputElement
  updatePosition(id, +target.value)
}
</script>


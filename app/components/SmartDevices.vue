<template>
  <div class="backdrop-blur-sm bg-white/10 border border-white/20 rounded-2xl p-6">
    <div class="flex items-center justify-between mb-6">
      <h2 class="text-2xl font-bold text-white">🔌 Smart Devices</h2>
      <button class="px-4 py-2 bg-white/10 hover:bg-white/20 rounded-lg text-white text-sm transition">
        + Add Device
      </button>
    </div>
    
    <div class="grid grid-cols-2 gap-4">
      <!-- Smart Plugs -->
      <div
        v-for="plug in smartPlugs"
        :key="plug.id"
        class="bg-white/5 rounded-xl p-4 border border-white/10 hover:bg-white/10 transition"
      >
        <div class="flex items-center justify-between mb-3">
          <div class="flex items-center gap-3">
            <div class="text-2xl">{{ plug.icon }}</div>
            <div>
              <div class="text-white font-medium text-sm">{{ plug.name }}</div>
              <div class="text-white/50 text-xs">{{ plug.room }}</div>
            </div>
          </div>
          <label class="relative inline-flex items-center cursor-pointer">
            <input
              type="checkbox"
              :checked="plug.isOn"
              @change="togglePlug(plug.id)"
              class="sr-only peer"
            />
            <div class="w-9 h-5 bg-gray-700 peer-focus:outline-none rounded-full peer peer-checked:after:translate-x-full peer-checked:after:border-white after:content-[''] after:absolute after:top-[2px] after:left-[2px] after:bg-white after:rounded-full after:h-4 after:w-4 after:transition-all peer-checked:bg-yellow-500"></div>
          </label>
        </div>
        <div v-if="plug.isOn" class="text-white/60 text-xs">
          Power: {{ plug.power }}W
        </div>
      </div>
      
      <!-- Smart Speakers -->
      <div
        v-for="speaker in speakers"
        :key="speaker.id"
        class="bg-white/5 rounded-xl p-4 border border-white/10 hover:bg-white/10 transition"
      >
        <div class="flex items-center justify-between mb-3">
          <div class="flex items-center gap-3">
            <div class="text-2xl">{{ speaker.icon }}</div>
            <div>
              <div class="text-white font-medium text-sm">{{ speaker.name }}</div>
              <div class="text-white/50 text-xs">{{ speaker.room }}</div>
            </div>
          </div>
          <div
            class="w-2 h-2 rounded-full"
            :class="speaker.isPlaying ? 'bg-green-400 shadow-lg shadow-green-400/50 animate-pulse' : 'bg-gray-500'"
          ></div>
        </div>
        <div v-if="speaker.isPlaying" class="space-y-2">
          <div class="text-white/70 text-xs">{{ speaker.currentTrack }}</div>
          <div class="flex items-center gap-2">
            <input
              type="range"
              :value="speaker.volume"
              @input="handleVolumeChange(speaker.id, $event)"
              min="0"
              max="100"
              class="flex-1 h-1 bg-gray-700 rounded-lg appearance-none cursor-pointer accent-purple-500"
            />
            <span class="text-white/70 text-xs w-8">{{ speaker.volume }}%</span>
          </div>
        </div>
        <div v-else class="text-white/50 text-xs">Not playing</div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
const props = defineProps<{
  smartPlugs: Array<{
    id: number
    name: string
    room: string
    icon: string
    isOn: boolean
    power: number
  }>
  speakers: Array<{
    id: number
    name: string
    room: string
    icon: string
    isPlaying: boolean
    volume: number
    currentTrack?: string
  }>
}>()

const emit = defineEmits<{
  togglePlug: [id: number]
  updateVolume: [id: number, volume: number]
}>()

const togglePlug = (id: number) => {
  emit('togglePlug', id)
}

const updateVolume = (id: number, volume: number) => {
  emit('updateVolume', id, volume)
}

const handleVolumeChange = (id: number, event: Event) => {
  const target = event.target as HTMLInputElement
  updateVolume(id, +target.value)
}
</script>


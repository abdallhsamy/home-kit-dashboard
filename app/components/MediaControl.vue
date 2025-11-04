<template>
  <div class="backdrop-blur-sm bg-white/10 border border-white/20 rounded-2xl p-6">
    <div class="flex items-center justify-between mb-6">
      <h2 class="text-2xl font-bold text-white">🎮 Media & Entertainment</h2>
      <button class="px-4 py-2 bg-white/10 hover:bg-white/20 rounded-lg text-white text-sm transition">
        Cast
      </button>
    </div>
    
    <!-- TV Control -->
    <div class="mb-6 bg-white/5 rounded-xl p-4 border border-white/10">
      <div class="flex items-center justify-between mb-4">
        <div class="flex items-center gap-3">
          <div class="text-3xl">📺</div>
          <div>
            <div class="text-white font-medium">{{ tv.name }}</div>
            <div class="text-white/50 text-xs">{{ tv.isOn ? tv.currentChannel : 'Off' }}</div>
          </div>
        </div>
        <label class="relative inline-flex items-center cursor-pointer">
          <input
            type="checkbox"
            :checked="tv.isOn"
            @change="$emit('toggle-tv')"
            class="sr-only peer"
          />
          <div class="w-11 h-6 bg-gray-700 peer-focus:outline-none rounded-full peer peer-checked:after:translate-x-full peer-checked:after:border-white after:content-[''] after:absolute after:top-[2px] after:left-[2px] after:bg-white after:rounded-full after:h-5 after:w-5 after:transition-all peer-checked:bg-purple-600"></div>
        </label>
      </div>
      
      <div v-if="tv.isOn" class="space-y-3">
        <div>
          <div class="flex items-center justify-between mb-2">
            <span class="text-white/70 text-sm">Volume</span>
            <span class="text-white text-sm font-medium">{{ tv.volume }}%</span>
          </div>
          <input
            type="range"
            :value="tv.volume"
            @input="handleVolumeChange($event)"
            min="0"
            max="100"
            class="w-full h-2 bg-gray-700 rounded-lg appearance-none cursor-pointer accent-purple-500"
          />
        </div>
        
        <div class="grid grid-cols-4 gap-2">
          <button
            v-for="channel in quickChannels"
            :key="channel"
            @click="$emit('change-channel', channel)"
            class="px-3 py-2 bg-white/10 hover:bg-white/20 rounded-lg text-white text-sm transition"
            :class="tv.currentChannel === channel ? 'bg-purple-600' : ''"
          >
            {{ channel }}
          </button>
        </div>
      </div>
    </div>
    
    <!-- Music Player -->
    <div class="bg-white/5 rounded-xl p-4 border border-white/10">
      <div class="flex items-center justify-between mb-4">
        <div class="flex items-center gap-3">
          <div class="text-3xl">🎵</div>
          <div>
            <div class="text-white font-medium">{{ musicPlayer.name }}</div>
            <div class="text-white/50 text-xs">{{ musicPlayer.isPlaying ? musicPlayer.currentTrack : 'Stopped' }}</div>
          </div>
        </div>
        <div
          class="w-3 h-3 rounded-full"
          :class="musicPlayer.isPlaying ? 'bg-green-400 shadow-lg shadow-green-400/50 animate-pulse' : 'bg-gray-500'"
        ></div>
      </div>
      
      <div v-if="musicPlayer.isPlaying" class="space-y-3">
        <div>
          <div class="flex items-center justify-between mb-2">
            <span class="text-white/70 text-sm">Volume</span>
            <span class="text-white text-sm font-medium">{{ musicPlayer.volume }}%</span>
          </div>
          <input
            type="range"
            :value="musicPlayer.volume"
            @input="handleMusicVolumeChange($event)"
            min="0"
            max="100"
            class="w-full h-2 bg-gray-700 rounded-lg appearance-none cursor-pointer accent-purple-500"
          />
        </div>
        
        <div class="flex items-center justify-center gap-3">
          <button
            @click="$emit('music-control', 'previous')"
            class="w-10 h-10 rounded-full bg-white/10 hover:bg-white/20 flex items-center justify-center text-white transition"
          >
            ⏮
          </button>
          <button
            @click="$emit('music-control', 'play-pause')"
            class="w-12 h-12 rounded-full bg-purple-600 hover:bg-purple-700 flex items-center justify-center text-white transition"
          >
            ⏸
          </button>
          <button
            @click="$emit('music-control', 'next')"
            class="w-10 h-10 rounded-full bg-white/10 hover:bg-white/20 flex items-center justify-center text-white transition"
          >
            ⏭
          </button>
        </div>
      </div>
      
      <button
        v-else
        @click="$emit('music-control', 'play-pause')"
        class="w-full px-4 py-2 bg-purple-600 hover:bg-purple-700 rounded-lg text-white text-sm font-medium transition"
      >
        ▶ Play Music
      </button>
    </div>
  </div>
</template>

<script setup lang="ts">
const props = defineProps<{
  tv: {
    name: string
    isOn: boolean
    volume: number
    currentChannel: string
  }
  musicPlayer: {
    name: string
    isPlaying: boolean
    volume: number
    currentTrack: string
  }
  quickChannels: string[]
}>()

const emit = defineEmits<{
  'toggle-tv': []
  'change-channel': [channel: string]
  'update-tv-volume': [volume: number]
  'music-control': [action: 'play-pause' | 'next' | 'previous']
  'update-music-volume': [volume: number]
}>()

const handleVolumeChange = (event: Event) => {
  const target = event.target as HTMLInputElement
  emit('update-tv-volume', +target.value)
}

const handleMusicVolumeChange = (event: Event) => {
  const target = event.target as HTMLInputElement
  emit('update-music-volume', +target.value)
}
</script>


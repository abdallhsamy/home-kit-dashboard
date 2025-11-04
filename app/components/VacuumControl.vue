<template>
  <div class="backdrop-blur-sm bg-white/10 border border-white/20 rounded-2xl p-6">
    <h2 class="text-2xl font-bold text-white mb-6">🤖 Vacuum & Robots</h2>
    
    <div class="space-y-4">
      <div
        v-for="vacuum in vacuums"
        :key="vacuum.id"
        class="bg-white/5 rounded-xl p-4 border border-white/10"
      >
        <div class="flex items-center justify-between mb-4">
          <div class="flex items-center gap-3">
            <div class="text-3xl">{{ vacuum.icon }}</div>
            <div>
              <div class="text-white font-medium">{{ vacuum.name }}</div>
              <div class="text-white/60 text-xs">{{ vacuum.status }}</div>
            </div>
          </div>
          <div
            class="w-3 h-3 rounded-full"
            :class="vacuum.isActive ? 'bg-green-400 shadow-lg shadow-green-400/50 animate-pulse' : 'bg-gray-500'"
          ></div>
        </div>
        
        <!-- Battery Level -->
        <div class="mb-4">
          <div class="flex items-center justify-between mb-2">
            <span class="text-white/70 text-sm">Battery</span>
            <span class="text-white text-sm font-medium">{{ vacuum.battery }}%</span>
          </div>
          <div class="h-2 bg-gray-700 rounded-full overflow-hidden">
            <div
              class="h-full rounded-full transition-all duration-500"
              :class="vacuum.battery > 50 ? 'bg-gradient-to-r from-green-500 to-emerald-500' : vacuum.battery > 20 ? 'bg-yellow-500' : 'bg-red-500'"
              :style="{ width: `${vacuum.battery}%` }"
            ></div>
          </div>
        </div>
        
        <!-- Cleaning Progress -->
        <div v-if="vacuum.isActive" class="mb-4">
          <div class="flex items-center justify-between mb-2">
            <span class="text-white/70 text-sm">Cleaning Progress</span>
            <span class="text-white text-sm font-medium">{{ vacuum.progress }}%</span>
          </div>
          <div class="h-2 bg-gray-700 rounded-full overflow-hidden">
            <div
              class="h-full bg-gradient-to-r from-purple-500 to-pink-500 rounded-full transition-all duration-500"
              :style="{ width: `${vacuum.progress}%` }"
            ></div>
          </div>
        </div>
        
        <!-- Controls -->
        <div class="flex gap-2">
          <button
            v-if="!vacuum.isActive"
            @click="startVacuum(vacuum.id)"
            class="flex-1 px-4 py-2 bg-green-600 hover:bg-green-700 rounded-lg text-white text-sm font-medium transition"
          >
            Start Cleaning
          </button>
          <button
            v-else
            @click="stopVacuum(vacuum.id)"
            class="flex-1 px-4 py-2 bg-red-600 hover:bg-red-700 rounded-lg text-white text-sm font-medium transition"
          >
            Stop
          </button>
          <button
            @click="returnToDock(vacuum.id)"
            class="px-4 py-2 bg-white/10 hover:bg-white/20 rounded-lg text-white text-sm transition"
            :disabled="vacuum.isDocked"
          >
            {{ vacuum.isDocked ? 'Docked' : 'Return to Dock' }}
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
const props = defineProps<{
  vacuums: Array<{
    id: number
    name: string
    icon: string
    status: string
    isActive: boolean
    battery: number
    progress: number
    isDocked: boolean
  }>
}>()

const emit = defineEmits<{
  start: [id: number]
  stop: [id: number]
  returnToDock: [id: number]
}>()

const startVacuum = (id: number) => {
  emit('start', id)
}

const stopVacuum = (id: number) => {
  emit('stop', id)
}

const returnToDock = (id: number) => {
  emit('returnToDock', id)
}
</script>


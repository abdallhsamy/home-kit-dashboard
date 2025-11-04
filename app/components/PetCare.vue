<template>
  <div class="backdrop-blur-sm bg-white/10 border border-white/20 rounded-2xl p-6">
    <h2 class="text-2xl font-bold text-white mb-6">🐾 Pet Care</h2>
    
    <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
      <!-- Pet Feeder -->
      <div class="bg-white/5 rounded-xl p-4 border border-white/10">
        <div class="flex items-center justify-between mb-4">
          <div class="flex items-center gap-3">
            <div class="text-3xl">{{ feeder.icon }}</div>
            <div>
              <div class="text-white font-medium text-sm">{{ feeder.name }}</div>
              <div class="text-white/50 text-xs">{{ feeder.petName }}</div>
            </div>
          </div>
          <div
            class="w-2 h-2 rounded-full"
            :class="feeder.isFull ? 'bg-green-400' : 'bg-yellow-400'"
          ></div>
        </div>
        
        <div class="space-y-3">
          <div class="flex items-center justify-between text-xs">
            <span class="text-white/60">Food Level</span>
            <span class="text-white font-medium">{{ feeder.foodLevel }}%</span>
          </div>
          <div class="h-2 bg-gray-700 rounded-full overflow-hidden">
            <div
              class="h-full rounded-full transition-all"
              :class="feeder.foodLevel > 50 ? 'bg-green-500' : feeder.foodLevel > 20 ? 'bg-yellow-500' : 'bg-red-500'"
              :style="{ width: `${feeder.foodLevel}%` }"
            ></div>
          </div>
          
          <div class="flex items-center justify-between text-xs">
            <span class="text-white/60">Next Meal</span>
            <span class="text-white/70">{{ feeder.nextMeal }}</span>
          </div>
          
          <button
            @click="$emit('feed', feeder.id)"
            :disabled="!feeder.isFull"
            class="w-full px-4 py-2 bg-purple-600 hover:bg-purple-700 disabled:opacity-50 disabled:cursor-not-allowed rounded-lg text-white text-sm font-medium transition"
          >
            {{ feeder.isFull ? 'Feed Now' : 'Refill Food' }}
          </button>
        </div>
      </div>
      
      <!-- Pet Camera -->
      <div class="bg-white/5 rounded-xl p-4 border border-white/10">
        <div class="flex items-center justify-between mb-4">
          <div class="flex items-center gap-3">
            <div class="text-3xl">{{ camera.icon }}</div>
            <div>
              <div class="text-white font-medium text-sm">{{ camera.name }}</div>
              <div class="text-white/50 text-xs">{{ camera.petName }}</div>
            </div>
          </div>
          <div
            class="w-2 h-2 rounded-full"
            :class="camera.isOnline ? 'bg-green-400' : 'bg-gray-500'"
          ></div>
        </div>
        
        <div class="aspect-video bg-gradient-to-br from-gray-800 to-gray-900 rounded-lg overflow-hidden border border-white/10 mb-3 relative">
          <div class="absolute inset-0 flex items-center justify-center">
            <div class="text-center">
              <div class="text-4xl mb-2 opacity-50">{{ camera.icon }}</div>
              <div class="text-white/40 text-xs">{{ camera.isOnline ? 'Live View' : 'Offline' }}</div>
            </div>
          </div>
          <div v-if="camera.motionDetected" class="absolute top-2 right-2 px-2 py-1 bg-red-500/80 rounded text-xs text-white">
            Motion Detected
          </div>
        </div>
        
        <button
          @click="$emit('view-camera', camera.id)"
          class="w-full px-4 py-2 bg-blue-600 hover:bg-blue-700 rounded-lg text-white text-sm font-medium transition"
        >
          View Fullscreen
        </button>
      </div>
    </div>
    
    <!-- Pet Activity -->
    <div class="mt-4 bg-white/5 rounded-xl p-4 border border-white/10">
      <h3 class="text-white/70 text-sm font-medium mb-3">Recent Activity</h3>
      <div class="space-y-2">
        <div
          v-for="activity in recentActivity"
          :key="activity.id"
          class="flex items-center gap-3 text-xs"
        >
          <div class="text-lg">{{ activity.icon }}</div>
          <div class="flex-1">
            <div class="text-white">{{ activity.description }}</div>
            <div class="text-white/50">{{ activity.time }}</div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
defineProps<{
  feeder: {
    id: number
    name: string
    petName: string
    icon: string
    isFull: boolean
    foodLevel: number
    nextMeal: string
  }
  camera: {
    id: number
    name: string
    petName: string
    icon: string
    isOnline: boolean
    motionDetected: boolean
  }
  recentActivity: Array<{
    id: number
    icon: string
    description: string
    time: string
  }>
}>()

defineEmits<{
  feed: [id: number]
  'view-camera': [id: number]
}>()
</script>


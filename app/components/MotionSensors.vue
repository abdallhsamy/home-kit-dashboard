<template>
  <div class="backdrop-blur-sm bg-white/10 border border-white/20 rounded-2xl p-6">
    <h2 class="text-2xl font-bold text-white mb-6">📡 Motion & Occupancy</h2>
    
    <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
      <div
        v-for="sensor in sensors"
        :key="sensor.id"
        class="bg-white/5 rounded-xl p-4 border border-white/10"
      >
        <div class="flex items-center justify-between mb-3">
          <div class="flex items-center gap-3">
            <div class="text-2xl">{{ sensor.icon }}</div>
            <div>
              <div class="text-white font-medium text-sm">{{ sensor.name }}</div>
              <div class="text-white/50 text-xs">{{ sensor.location }}</div>
            </div>
          </div>
          <div
            class="w-3 h-3 rounded-full"
            :class="sensor.isActive ? 'bg-green-400 shadow-lg shadow-green-400/50 animate-pulse' : 'bg-gray-500'"
          ></div>
        </div>
        
        <div class="space-y-2">
          <div class="flex items-center justify-between text-xs">
            <span class="text-white/60">Status</span>
            <span class="text-white font-medium">{{ sensor.isActive ? 'Motion Detected' : 'No Motion' }}</span>
          </div>
          <div class="flex items-center justify-between text-xs">
            <span class="text-white/60">Last Triggered</span>
            <span class="text-white/70">{{ sensor.lastTriggered }}</span>
          </div>
          <div class="flex items-center justify-between text-xs">
            <span class="text-white/60">Sensitivity</span>
            <div class="flex items-center gap-2">
              <input
                type="range"
                :value="sensor.sensitivity"
                min="0"
                max="100"
                class="w-20 h-1 bg-gray-700 rounded-lg appearance-none cursor-pointer accent-purple-500"
                disabled
              />
              <span class="text-white/70 text-xs w-8">{{ sensor.sensitivity }}%</span>
            </div>
          </div>
        </div>
      </div>
    </div>
    
    <!-- Occupancy Summary -->
    <div class="mt-6 bg-white/5 rounded-xl p-4 border border-white/10">
      <div class="flex items-center justify-between mb-3">
        <span class="text-white/70 text-sm font-medium">Room Occupancy</span>
        <span class="text-white font-bold">{{ occupiedRooms }}/{{ totalRooms }} Rooms</span>
      </div>
      <div class="grid grid-cols-2 md:grid-cols-4 gap-3">
        <div
          v-for="room in roomOccupancy"
          :key="room.name"
          class="text-center"
        >
          <div class="text-2xl mb-1">{{ room.icon }}</div>
          <div class="text-white/70 text-xs mb-1">{{ room.name }}</div>
          <div
            class="text-xs font-medium"
            :class="room.occupied ? 'text-green-400' : 'text-gray-500'"
          >
            {{ room.occupied ? 'Occupied' : 'Empty' }}
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { computed } from 'vue'

const props = defineProps<{
  sensors: Array<{
    id: number
    name: string
    location: string
    icon: string
    isActive: boolean
    lastTriggered: string
    sensitivity: number
  }>
  roomOccupancy: Array<{
    name: string
    icon: string
    occupied: boolean
  }>
}>()

const occupiedRooms = computed(() => props.roomOccupancy.filter(r => r.occupied).length)
const totalRooms = computed(() => props.roomOccupancy.length)
</script>


<template>
  <div class="backdrop-blur-sm bg-white/10 border border-white/20 rounded-2xl p-6">
    <h2 class="text-2xl font-bold text-white mb-6">💚 Device Health</h2>
    
    <!-- Overall Status -->
    <div class="mb-6 bg-white/5 rounded-xl p-4 border border-white/10">
      <div class="flex items-center justify-between mb-3">
        <span class="text-white/70 text-sm">System Status</span>
        <div class="flex items-center gap-2">
          <div class="w-2 h-2 rounded-full bg-green-400 shadow-lg shadow-green-400/50 animate-pulse"></div>
          <span class="text-green-400 text-sm font-medium">All Systems Operational</span>
        </div>
      </div>
      <div class="grid grid-cols-3 gap-4 text-center">
        <div>
          <div class="text-2xl font-bold text-white">{{ onlineDevices }}</div>
          <div class="text-white/60 text-xs">Online</div>
        </div>
        <div>
          <div class="text-2xl font-bold text-white">{{ offlineDevices }}</div>
          <div class="text-white/60 text-xs">Offline</div>
        </div>
        <div>
          <div class="text-2xl font-bold text-white">{{ totalDevices }}</div>
          <div class="text-white/60 text-xs">Total</div>
        </div>
      </div>
    </div>
    
    <!-- Device List -->
    <div class="space-y-2 max-h-64 overflow-y-auto">
      <div
        v-for="device in devices"
        :key="device.id"
        class="bg-white/5 rounded-lg p-3 border border-white/10 flex items-center justify-between"
      >
        <div class="flex items-center gap-3 flex-1 min-w-0">
          <div class="text-xl">{{ device.icon }}</div>
          <div class="flex-1 min-w-0">
            <div class="text-white text-sm font-medium truncate">{{ device.name }}</div>
            <div class="text-white/50 text-xs">{{ device.type }}</div>
          </div>
        </div>
        <div class="flex items-center gap-3">
          <div
            class="w-2 h-2 rounded-full"
            :class="device.status === 'online' ? 'bg-green-400 shadow-lg shadow-green-400/50' : 'bg-red-400'"
          ></div>
          <div v-if="device.battery !== undefined" class="text-xs text-white/60">
            {{ device.battery }}%
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { computed } from 'vue'

const props = defineProps<{
  devices: Array<{
    id: number
    name: string
    type: string
    icon: string
    status: 'online' | 'offline'
    battery?: number
  }>
}>()

const onlineDevices = computed(() => props.devices.filter(d => d.status === 'online').length)
const offlineDevices = computed(() => props.devices.filter(d => d.status === 'offline').length)
const totalDevices = computed(() => props.devices.length)
</script>


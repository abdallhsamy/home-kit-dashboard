<template>
  <div class="backdrop-blur-sm bg-white/10 border border-white/20 rounded-2xl p-6">
    <h2 class="text-2xl font-bold text-white mb-6">🛡️ Safety Sensors</h2>
    
    <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
      <!-- Smoke Detectors -->
      <div
        v-for="sensor in sensors"
        :key="sensor.id"
        class="bg-white/5 rounded-xl p-4 border border-white/10"
        :class="sensor.alert ? 'border-red-500/50 bg-red-500/10' : ''"
      >
        <div class="flex items-center justify-between mb-3">
          <div class="flex items-center gap-3">
            <div class="text-3xl">{{ sensor.icon }}</div>
            <div>
              <div class="text-white font-medium">{{ sensor.name }}</div>
              <div class="text-white/50 text-xs">{{ sensor.location }}</div>
            </div>
          </div>
          <div
            class="px-3 py-1 rounded-full text-xs font-medium"
            :class="sensor.status === 'normal' ? 'bg-green-500/20 text-green-300' : 'bg-red-500/20 text-red-300 animate-pulse'"
          >
            {{ sensor.status === 'normal' ? 'Normal' : 'Alert!' }}
          </div>
        </div>
        
        <div class="space-y-2 text-xs">
          <div class="flex items-center justify-between">
            <span class="text-white/60">Status</span>
            <span class="text-white font-medium">{{ sensor.statusText }}</span>
          </div>
          <div class="flex items-center justify-between">
            <span class="text-white/60">Last Test</span>
            <span class="text-white/70">{{ sensor.lastTest }}</span>
          </div>
          <div v-if="sensor.battery !== undefined" class="flex items-center justify-between">
            <span class="text-white/60">Battery</span>
            <span
              class="font-medium"
              :class="sensor.battery > 20 ? 'text-green-400' : 'text-red-400'"
            >
              {{ sensor.battery }}%
            </span>
          </div>
        </div>
        
        <!-- Alert Banner -->
        <div v-if="sensor.alert" class="mt-3 bg-red-500/20 border border-red-500/30 rounded-lg p-2">
          <div class="text-red-300 text-xs font-medium">⚠️ {{ sensor.alertMessage }}</div>
        </div>
      </div>
    </div>
    
    <!-- Safety Summary -->
    <div class="mt-6 bg-white/5 rounded-xl p-4 border border-white/10">
      <div class="flex items-center justify-between">
        <span class="text-white/70 text-sm font-medium">System Status</span>
        <div class="flex items-center gap-2">
          <div class="w-2 h-2 rounded-full bg-green-400 shadow-lg shadow-green-400/50"></div>
          <span class="text-green-400 text-sm font-medium">All Systems Normal</span>
        </div>
      </div>
      <div class="mt-3 grid grid-cols-3 gap-4 text-center">
        <div>
          <div class="text-white font-bold text-xl">{{ normalCount }}</div>
          <div class="text-white/60 text-xs">Normal</div>
        </div>
        <div>
          <div class="text-yellow-400 font-bold text-xl">{{ warningCount }}</div>
          <div class="text-white/60 text-xs">Warnings</div>
        </div>
        <div>
          <div class="text-red-400 font-bold text-xl">{{ alertCount }}</div>
          <div class="text-white/60 text-xs">Alerts</div>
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
    type: 'smoke' | 'co' | 'water' | 'gas'
    status: 'normal' | 'warning' | 'alert'
    statusText: string
    lastTest: string
    battery?: number
    alert: boolean
    alertMessage?: string
  }>
}>()

const normalCount = computed(() => props.sensors.filter(s => s.status === 'normal').length)
const warningCount = computed(() => props.sensors.filter(s => s.status === 'warning').length)
const alertCount = computed(() => props.sensors.filter(s => s.status === 'alert').length)
</script>


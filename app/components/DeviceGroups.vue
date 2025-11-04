<template>
  <div class="backdrop-blur-sm bg-white/10 border border-white/20 rounded-2xl p-6">
    <div class="flex items-center justify-between mb-6">
      <h2 class="text-2xl font-bold text-white">📦 Device Groups</h2>
      <button class="px-4 py-2 bg-white/10 hover:bg-white/20 rounded-lg text-white text-sm transition">
        + Create Group
      </button>
    </div>
    
    <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
      <div
        v-for="group in groups"
        :key="group.id"
        class="bg-white/5 rounded-xl p-4 border border-white/10 hover:bg-white/10 transition"
      >
        <div class="flex items-center justify-between mb-4">
          <div class="flex items-center gap-3">
            <div class="text-2xl">{{ group.icon }}</div>
            <div>
              <div class="text-white font-medium">{{ group.name }}</div>
              <div class="text-white/50 text-xs">{{ group.deviceCount }} devices</div>
            </div>
          </div>
          <div
            class="w-2 h-2 rounded-full"
            :class="group.allOn ? 'bg-green-400 shadow-lg shadow-green-400/50' : 'bg-gray-500'"
          ></div>
        </div>
        
        <!-- Device List -->
        <div class="space-y-2 mb-4">
          <div
            v-for="device in group.devices"
            :key="device.id"
            class="flex items-center justify-between bg-white/5 rounded-lg p-2"
          >
            <div class="flex items-center gap-2">
              <div class="text-sm">{{ device.icon }}</div>
              <span class="text-white/70 text-xs">{{ device.name }}</span>
            </div>
            <div
              class="w-1.5 h-1.5 rounded-full"
              :class="device.isOn ? 'bg-green-400' : 'bg-gray-500'"
            ></div>
          </div>
        </div>
        
        <!-- Group Controls -->
        <div class="flex gap-2">
          <button
            @click="$emit('toggle-group', group.id)"
            class="flex-1 px-4 py-2 rounded-lg text-sm font-medium transition"
            :class="group.allOn
              ? 'bg-red-600 hover:bg-red-700 text-white'
              : 'bg-green-600 hover:bg-green-700 text-white'"
          >
            {{ group.allOn ? 'Turn All Off' : 'Turn All On' }}
          </button>
          <button
            @click="$emit('edit-group', group.id)"
            class="px-4 py-2 bg-white/10 hover:bg-white/20 rounded-lg text-white text-sm transition"
          >
            Edit
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { computed } from 'vue'

const props = defineProps<{
  groups: Array<{
    id: number
    name: string
    icon: string
    devices: Array<{
      id: number
      name: string
      icon: string
      isOn: boolean
    }>
  }>
}>()

const emit = defineEmits<{
  'toggle-group': [id: number]
  'edit-group': [id: number]
}>()

// Computed property for each group
const groupsWithStatus = computed(() => {
  return props.groups.map(group => ({
    ...group,
    deviceCount: group.devices.length,
    allOn: group.devices.every(d => d.isOn),
  }))
})
</script>


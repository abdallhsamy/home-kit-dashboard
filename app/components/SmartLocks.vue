<template>
  <div class="backdrop-blur-sm bg-white/10 border border-white/20 rounded-2xl p-6">
    <div class="flex items-center justify-between mb-6">
      <h2 class="text-2xl font-bold text-white">🔐 Smart Locks</h2>
      <button class="px-4 py-2 bg-white/10 hover:bg-white/20 rounded-lg text-white text-sm transition">
        + Add Code
      </button>
    </div>
    
    <div class="space-y-4">
      <div
        v-for="lock in locks"
        :key="lock.id"
        class="bg-white/5 rounded-xl p-4 border border-white/10"
      >
        <div class="flex items-center justify-between mb-4">
          <div class="flex items-center gap-3">
            <div class="text-2xl">{{ lock.icon }}</div>
            <div>
              <div class="text-white font-medium">{{ lock.name }}</div>
              <div class="text-white/50 text-xs">{{ lock.location }}</div>
            </div>
          </div>
          <div class="flex items-center gap-2">
            <div
              class="w-2 h-2 rounded-full"
              :class="lock.isLocked ? 'bg-green-400' : 'bg-red-400'"
            ></div>
            <span class="text-white/70 text-sm">{{ lock.isLocked ? 'Locked' : 'Unlocked' }}</span>
          </div>
        </div>
        
        <!-- Lock Controls -->
        <div class="flex gap-2 mb-4">
          <button
            @click="$emit('lock', lock.id)"
            :disabled="lock.isLocked"
            class="flex-1 px-4 py-2 rounded-lg text-sm font-medium transition disabled:opacity-50 disabled:cursor-not-allowed"
            :class="lock.isLocked ? 'bg-white/10 text-white/50' : 'bg-green-600 hover:bg-green-700 text-white'"
          >
            🔒 Lock
          </button>
          <button
            @click="$emit('unlock', lock.id)"
            :disabled="!lock.isLocked"
            class="flex-1 px-4 py-2 rounded-lg text-sm font-medium transition disabled:opacity-50 disabled:cursor-not-allowed"
            :class="!lock.isLocked ? 'bg-white/10 text-white/50' : 'bg-red-600 hover:bg-red-700 text-white'"
          >
            🔓 Unlock
          </button>
        </div>
        
        <!-- Access Codes -->
        <div class="border-t border-white/10 pt-4">
          <div class="text-white/70 text-xs font-medium mb-3">Access Codes</div>
          <div class="space-y-2">
            <div
              v-for="code in lock.accessCodes"
              :key="code.id"
              class="flex items-center justify-between bg-white/5 rounded-lg p-2"
            >
              <div class="flex items-center gap-2">
                <div class="text-lg">{{ code.icon }}</div>
                <div>
                  <div class="text-white text-sm">{{ code.name }}</div>
                  <div class="text-white/50 text-xs">Code: ••••</div>
                </div>
              </div>
              <div class="flex items-center gap-2">
                <span
                  class="text-xs px-2 py-1 rounded"
                  :class="code.active ? 'bg-green-500/20 text-green-300' : 'bg-gray-500/20 text-gray-400'"
                >
                  {{ code.active ? 'Active' : 'Inactive' }}
                </span>
                <button class="text-white/40 hover:text-white/70 transition">
                  ⋯
                </button>
              </div>
            </div>
          </div>
        </div>
        
        <!-- Battery Status -->
        <div v-if="lock.battery !== undefined" class="mt-4 pt-4 border-t border-white/10">
          <div class="flex items-center justify-between mb-2">
            <span class="text-white/70 text-xs">Battery</span>
            <span class="text-white text-xs font-medium">{{ lock.battery }}%</span>
          </div>
          <div class="h-1.5 bg-gray-700 rounded-full overflow-hidden">
            <div
              class="h-full rounded-full transition-all"
              :class="lock.battery > 50 ? 'bg-green-500' : lock.battery > 20 ? 'bg-yellow-500' : 'bg-red-500'"
              :style="{ width: `${lock.battery}%` }"
            ></div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
defineProps<{
  locks: Array<{
    id: number
    name: string
    location: string
    icon: string
    isLocked: boolean
    battery?: number
    accessCodes: Array<{
      id: number
      name: string
      icon: string
      active: boolean
    }>
  }>
}>()

defineEmits<{
  lock: [id: number]
  unlock: [id: number]
}>()
</script>


<template>
  <div class="backdrop-blur-sm bg-white/10 border border-white/20 rounded-2xl p-6">
    <div class="flex items-center justify-between mb-6">
      <h2 class="text-2xl font-bold text-white">⏰ Automations</h2>
      <button
        @click="showAddModal = true"
        class="px-4 py-2 bg-purple-600 hover:bg-purple-700 rounded-lg text-white text-sm transition"
      >
        + Add
      </button>
    </div>
    
    <div class="space-y-3">
      <div
        v-for="automation in automations"
        :key="automation.id"
        class="bg-white/5 rounded-xl p-4 border border-white/10 hover:bg-white/10 transition"
      >
        <div class="flex items-start justify-between">
          <div class="flex-1">
            <div class="flex items-center gap-3 mb-2">
              <div class="text-2xl">{{ automation.icon }}</div>
              <div>
                <div class="text-white font-medium">{{ automation.name }}</div>
                <div class="text-white/60 text-xs mt-1">{{ automation.description }}</div>
              </div>
            </div>
            <div class="flex items-center gap-4 text-xs text-white/50">
              <span>{{ automation.trigger }}</span>
              <span v-if="automation.nextRun" class="flex items-center gap-1">
                <span>Next:</span>
                <span class="text-purple-300">{{ automation.nextRun }}</span>
              </span>
            </div>
          </div>
          <div class="flex items-center gap-2">
            <label class="relative inline-flex items-center cursor-pointer">
              <input
                type="checkbox"
                :checked="automation.enabled"
                @change="toggleAutomation(automation.id)"
                class="sr-only peer"
              />
              <div class="w-11 h-6 bg-gray-700 peer-focus:outline-none rounded-full peer peer-checked:after:translate-x-full peer-checked:after:border-white after:content-[''] after:absolute after:top-[2px] after:left-[2px] after:bg-white after:rounded-full after:h-5 after:w-5 after:transition-all peer-checked:bg-green-600"></div>
            </label>
            <button class="text-white/40 hover:text-white/70 transition">
              <span class="text-sm">⋯</span>
            </button>
          </div>
        </div>
      </div>
    </div>
    
    <!-- Empty State -->
    <div v-if="automations.length === 0" class="text-center py-8">
      <div class="text-4xl mb-3 opacity-50">⏰</div>
      <div class="text-white/60 text-sm">No automations yet</div>
      <button
        @click="showAddModal = true"
        class="mt-4 px-4 py-2 bg-purple-600 hover:bg-purple-700 rounded-lg text-white text-sm transition"
      >
        Create Your First Automation
      </button>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'

const props = defineProps<{
  automations: Array<{
    id: number
    name: string
    description: string
    icon: string
    trigger: string
    enabled: boolean
    nextRun?: string
  }>
}>()

const emit = defineEmits<{
  toggle: [id: number]
  add: []
}>()

const showAddModal = ref(false)

const toggleAutomation = (id: number) => {
  emit('toggle', id)
}
</script>


<template>
  <div class="backdrop-blur-sm bg-white/10 border border-white/20 rounded-2xl p-4">
    <div class="flex items-center gap-3 overflow-x-auto scrollbar-hide">
      <button
        v-for="room in rooms"
        :key="room.id"
        @click="$emit('select', room.id)"
        class="flex-shrink-0 px-4 py-2 rounded-xl text-sm font-medium transition-all duration-300 whitespace-nowrap"
        :class="selectedRoom === room.id
          ? 'bg-gradient-to-r from-purple-600 to-pink-600 text-white shadow-lg shadow-purple-600/50'
          : 'bg-white/5 text-white/70 hover:bg-white/10'"
      >
        <span class="mr-2">{{ room.icon }}</span>
        {{ room.name }}
        <span v-if="room.deviceCount" class="ml-2 text-xs opacity-70">({{ room.deviceCount }})</span>
      </button>
    </div>
  </div>
</template>

<script setup lang="ts">
defineProps<{
  rooms: Array<{
    id: string
    name: string
    icon: string
    deviceCount?: number
  }>
  selectedRoom: string
}>()

defineEmits<{
  select: [roomId: string]
}>()
</script>

<style scoped>
.scrollbar-hide {
  -ms-overflow-style: none;
  scrollbar-width: none;
}
.scrollbar-hide::-webkit-scrollbar {
  display: none;
}
</style>


<template>
  <div class="relative">
    <!-- Notification Bell with Badge -->
    <button
      @click="showNotifications = !showNotifications"
      class="relative px-4 py-2 bg-white/10 backdrop-blur-sm rounded-lg text-white hover:bg-white/20 transition z-50"
    >
      <span class="text-sm">🔔</span>
      <span
        v-if="unreadCount > 0"
        class="absolute -top-1 -right-1 w-5 h-5 bg-red-500 rounded-full flex items-center justify-center text-xs font-bold"
      >
        {{ unreadCount > 9 ? '9+' : unreadCount }}
      </span>
    </button>

    <!-- Notifications Panel -->
    <Teleport to="body">
      <Transition name="fade">
        <div
          v-if="showNotifications"
          class="fixed inset-0 z-[9999] flex items-start justify-end p-6 pointer-events-none"
        >
          <!-- Backdrop overlay -->
          <div
            @click="showNotifications = false"
            class="absolute inset-0 bg-black/30 backdrop-blur-sm pointer-events-auto"
          ></div>
          
          <!-- Notifications Container -->
          <div class="w-full max-w-md space-y-4 pointer-events-auto relative max-h-[80vh] overflow-y-auto">
            <div class="sticky top-0 bg-slate-900/95 backdrop-blur-sm border-b border-white/10 p-4 rounded-t-xl mb-2">
              <div class="flex items-center justify-between">
                <h3 class="text-white font-bold">Notifications</h3>
                <button
                  @click="showNotifications = false"
                  class="text-white/60 hover:text-white transition"
                >
                  ✕
                </button>
              </div>
            </div>
            
            <div class="space-y-3">
              <div
                v-for="notification in notifications"
                :key="notification.id"
                class="backdrop-blur-sm bg-white/10 border border-white/20 rounded-xl p-4 shadow-2xl"
                :class="getNotificationColor(notification.type).bg"
              >
                <div class="flex items-start gap-3">
                  <div class="text-2xl flex-shrink-0">{{ notification.icon }}</div>
                  <div class="flex-1 min-w-0">
                    <div class="flex items-start justify-between gap-2">
                      <div class="text-white font-medium mb-1">{{ notification.title }}</div>
                      <button
                        @click.stop="dismiss(notification.id)"
                        class="text-white/40 hover:text-white/70 transition flex-shrink-0"
                      >
                        ✕
                      </button>
                    </div>
                    <div class="text-white/70 text-sm mb-2">{{ notification.message }}</div>
                    <div class="flex items-center justify-between">
                      <div class="text-white/50 text-xs">{{ notification.time }}</div>
                      <button
                        v-if="!notification.read"
                        @click.stop="markAsRead(notification.id)"
                        class="text-purple-300 hover:text-purple-200 text-xs transition"
                      >
                        Mark as read
                      </button>
                    </div>
                  </div>
                </div>
              </div>
              
              <div v-if="notifications.length === 0" class="text-center py-8 text-white/50 text-sm">
                No notifications
              </div>
            </div>
          </div>
        </div>
      </Transition>
    </Teleport>
  </div>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue'

const props = defineProps<{
  notifications: Array<{
    id: number
    type: 'info' | 'warning' | 'error' | 'success'
    title: string
    message: string
    icon: string
    time: string
    read: boolean
  }>
}>()

const emit = defineEmits<{
  dismiss: [id: number]
  markRead: [id: number]
}>()

const showNotifications = ref(false)

const unreadCount = computed(() => props.notifications.filter(n => !n.read).length)

const dismiss = (id: number) => {
  emit('dismiss', id)
  if (props.notifications.length === 1) {
    showNotifications.value = false
  }
}

const markAsRead = (id: number) => {
  emit('markRead', id)
}

const getNotificationColor = (type: string) => {
  const colors = {
    info: { bg: 'bg-blue-500/20 border-blue-500/30' },
    warning: { bg: 'bg-yellow-500/20 border-yellow-500/30' },
    error: { bg: 'bg-red-500/20 border-red-500/30' },
    success: { bg: 'bg-green-500/20 border-green-500/30' },
  }
  return colors[type as keyof typeof colors] || colors.info
}
</script>

<style scoped>
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.3s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}

/* Ensure notifications are above everything */
:deep(.fixed) {
  position: fixed !important;
  z-index: 9999 !important;
}
</style>


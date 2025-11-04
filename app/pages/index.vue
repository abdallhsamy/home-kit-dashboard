<template>
  <div class="min-h-screen bg-gradient-to-br from-slate-900 via-purple-900 to-slate-900">
    <!-- Header -->
    <header class="p-6 border-b border-white/10 backdrop-blur-sm bg-white/5">
      <div class="max-w-[1920px] mx-auto flex items-center justify-between">
        <div>
          <h1 class="text-3xl font-bold text-white">Home Assistant</h1>
          <p class="text-purple-200 mt-1">Welcome back, Abdallah Samy</p>
        </div>
        <div class="flex items-center gap-4">
          <NotificationsPanel
            :notifications="notifications"
            @dismiss="dismissNotification"
            @mark-read="markNotificationRead"
          />
          <div class="w-12 h-12 rounded-full bg-gradient-to-br from-purple-500 to-pink-500 flex items-center justify-center text-white font-bold">
            A
          </div>
        </div>
      </div>
    </header>

    <!-- Main Dashboard -->
    <main class="max-w-[1920px] mx-auto p-6">
      <!-- Room Selector -->
      <RoomSelector
        :rooms="rooms"
        :selected-room="selectedRoom"
        @select="selectRoom"
        class="mb-6"
      />

      <!-- Quick Stats -->
      <div class="grid grid-cols-2 md:grid-cols-4 lg:grid-cols-6 gap-4 mb-8">
        <QuickStatCard
          title="Temperature"
          :value="`${temperature}°C`"
          icon="🌡️"
          :trend="'up'"
          color="from-orange-500 to-red-500"
        />
        <QuickStatCard
          title="Humidity"
          :value="`${humidity}%`"
          icon="💧"
          :trend="'stable'"
          color="from-blue-500 to-cyan-500"
        />
        <QuickStatCard
          title="Air Quality"
          :value="`AQI ${airQuality.aqi}`"
          icon="🌬️"
          :trend="'stable'"
          color="from-green-500 to-emerald-500"
        />
        <QuickStatCard
          title="Energy Today"
          :value="`${energyUsage} kWh`"
          icon="⚡"
          :trend="'down'"
          color="from-yellow-500 to-orange-500"
        />
        <QuickStatCard
          title="Active Devices"
          :value="`${activeDevices}`"
          icon="🏠"
          :trend="'stable'"
          color="from-purple-500 to-pink-500"
        />
        <QuickStatCard
          title="Security"
          :value="alarmStatus === 'armed' ? 'Armed' : 'Disarmed'"
          icon="🔒"
          :trend="'stable'"
          color="from-red-500 to-orange-500"
        />
      </div>

      <!-- Tab Navigation -->
      <div class="mb-6 flex items-center gap-2 overflow-x-auto scrollbar-hide">
        <button
          v-for="tab in tabs"
          :key="tab.id"
          @click="activeTab = tab.id"
          class="px-6 py-3 rounded-xl text-sm font-medium transition-all whitespace-nowrap"
          :class="activeTab === tab.id
            ? 'bg-gradient-to-r from-purple-600 to-pink-600 text-white shadow-lg shadow-purple-600/50'
            : 'bg-white/10 text-white/70 hover:bg-white/20'"
        >
          <span class="mr-2">{{ tab.icon }}</span>
          {{ tab.name }}
        </button>
      </div>

      <!-- Tab Content -->
      <div v-if="activeTab === 'overview'" class="space-y-6">
        <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
          <!-- Left Column -->
          <div class="lg:col-span-2 space-y-6">
            <LightsControl :lights="lights" @toggle="toggleLight" @brightness="updateBrightness" />
            <ClimateControl
              :temperature="temperature"
              :target-temp="targetTemperature"
              :humidity="humidity"
              @update="updateClimate"
            />
            <SecurityPanel
              :doors="doors"
              :windows="windows"
              :alarm-status="alarmStatus"
              @toggle="toggleSecurity"
            />
            <BlindsControl
              :blinds="blinds"
              @toggle="toggleBlind"
              @update-position="updateBlindPosition"
            />
          </div>

          <!-- Right Column -->
          <div class="space-y-6">
            <WeatherWidget
              :weather="weather"
              :location="location"
              :forecasts="weatherForecasts"
            />
            <EnergyUsage :usage="energyData" />
            <QuickScenes :scenes="scenes" @activate="activateScene" />
            <VoiceAssistant
              :assistant="voiceAssistant"
              :recent-commands="voiceCommands"
              @toggle-listening="toggleVoiceListening"
            />
          </div>
        </div>
      </div>

      <div v-if="activeTab === 'devices'" class="space-y-6">
        <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
          <SmartDevices
            :smart-plugs="smartPlugs"
            :speakers="speakers"
            @toggle-plug="togglePlug"
            @update-volume="updateVolume"
          />
          <DeviceHealth :devices="allDevices" />
        </div>
        <VacuumControl
          :vacuums="vacuums"
          @start="startVacuum"
          @stop="stopVacuum"
          @return-to-dock="returnVacuumToDock"
        />
      </div>

      <div v-if="activeTab === 'security'" class="space-y-6">
        <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
          <SecurityPanel
            :doors="doors"
            :windows="windows"
            :alarm-status="alarmStatus"
            @toggle="toggleSecurity"
          />
          <CameraFeeds :cameras="cameras" @select="selectCamera" />
        </div>
      </div>

      <div v-if="activeTab === 'automation'" class="space-y-6">
        <AutomationsPanel
          :automations="automations"
          @toggle="toggleAutomation"
          @add="addAutomation"
        />
      </div>

      <div v-if="activeTab === 'analytics'" class="space-y-6">
        <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
          <EnergyUsage :usage="energyData" />
          <AirQualityMonitor :air-quality="airQuality" />
        </div>
        <RecentActivity :activities="recentActivities" />
        <MaintenanceReminders
          :upcoming-items="maintenanceItems.upcoming"
          :completed-items="maintenanceItems.completed"
          @complete="handleMaintenanceComplete"
          @snooze="handleMaintenanceSnooze"
        />
      </div>

      <div v-if="activeTab === 'schedule'" class="space-y-6">
        <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
          <CalendarSchedule
            :today-events="calendarEvents.today"
            :upcoming-events="calendarEvents.upcoming"
          />
          <MotionSensors
            :sensors="motionSensors"
            :room-occupancy="roomOccupancy"
          />
        </div>
        <LaundryControl
          :washer="washer"
          :dryer="dryer"
          @start="handleLaundryStart"
          @stop="handleLaundryStop"
        />
        <IrrigationSystem
          :zones="irrigationZones"
          @start="handleIrrigationStart"
          @stop="handleIrrigationStop"
          @schedule="handleIrrigationSchedule"
        />
      </div>

      <div v-if="activeTab === 'safety'" class="space-y-6">
        <SafetySensors :sensors="safetySensors" />
        <SmartLocks
          :locks="smartLocks"
          @lock="handleLock"
          @unlock="handleUnlock"
        />
      </div>

      <div v-if="activeTab === 'media'" class="space-y-6">
        <MediaControl
          :tv="tv"
          :music-player="musicPlayer"
          :quick-channels="quickChannels"
          @toggle-tv="toggleTV"
          @change-channel="changeChannel"
          @update-tv-volume="updateTVVolume"
          @music-control="handleMusicControl"
          @update-music-volume="updateMusicVolume"
        />
        <PetCare
          :feeder="petFeeder"
          :camera="petCamera"
          :recent-activity="petActivity"
          @feed="handlePetFeed"
          @view-camera="handlePetCameraView"
        />
        <DeviceGroups
          :groups="deviceGroups"
          @toggle-group="toggleDeviceGroup"
          @edit-group="editDeviceGroup"
        />
      </div>

      <div v-if="activeTab === 'rooms'" class="space-y-6">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
          <div
            v-for="room in rooms"
            :key="room.id"
            class="backdrop-blur-sm bg-white/10 border border-white/20 rounded-2xl p-6 hover:bg-white/15 transition cursor-pointer"
            @click="selectRoom(room.id)"
          >
            <div class="text-4xl mb-4">{{ room.icon }}</div>
            <h3 class="text-xl font-bold text-white mb-2">{{ room.name }}</h3>
            <div class="text-white/60 text-sm mb-4">{{ room.deviceCount || 0 }} devices</div>
            <div class="flex items-center gap-2 text-sm">
              <div class="w-2 h-2 rounded-full bg-green-400"></div>
              <span class="text-white/70">All systems operational</span>
            </div>
          </div>
        </div>
      </div>
    </main>
    <!-- Credit Badge -->
    <div class="fixed bottom-4 right-4 z-[9998] flex items-center gap-2">
      <a
        href="https://www.linkedin.com/in/abdallah-samy/"
        target="_blank"
        rel="noopener noreferrer"
        class="group inline-flex items-center gap-2 px-3 py-2 rounded-xl text-xs font-medium backdrop-blur-sm bg-white/10 hover:bg-white/20 border border-white/20 text-white transition"
        title="Design by Abdallah Samy"
      >
        <span class="opacity-80 group-hover:opacity-100 transition">Design by</span>
        <span class="font-semibold">Abdallah Samy</span>
      </a>
      <a
        href="https://github.com/abdallhsamy/home-kit-dashboard"
        target="_blank"
        rel="noopener noreferrer"
        class="inline-flex items-center gap-2 px-3 py-2 rounded-xl text-xs font-medium backdrop-blur-sm bg-white/10 hover:bg-white/20 border border-white/20 text-white transition"
        title="View on GitHub"
      >
        <span class="opacity-80">GitHub</span>
        <span>↗</span>
      </a>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, reactive } from 'vue'

// Tab Management
const tabs = [
  { id: 'overview', name: 'Overview', icon: '🏠' },
  { id: 'devices', name: 'Devices', icon: '🔌' },
  { id: 'security', name: 'Security', icon: '🔒' },
  { id: 'automation', name: 'Automation', icon: '⏰' },
  { id: 'analytics', name: 'Analytics', icon: '📊' },
  { id: 'schedule', name: 'Schedule', icon: '📅' },
  { id: 'safety', name: 'Safety', icon: '🛡️' },
  { id: 'media', name: 'Media', icon: '🎮' },
  { id: 'rooms', name: 'Rooms', icon: '🚪' },
]
const activeTab = ref('overview')

// Room Management
const rooms = reactive([
  { id: 'all', name: 'All Rooms', icon: '🏠', deviceCount: 24 },
  { id: 'living', name: 'Living Room', icon: '🛋️', deviceCount: 6 },
  { id: 'kitchen', name: 'Kitchen', icon: '🍳', deviceCount: 4 },
  { id: 'bedroom', name: 'Bedroom', icon: '🛏️', deviceCount: 5 },
  { id: 'office', name: 'Office', icon: '💼', deviceCount: 3 },
  { id: 'garage', name: 'Garage', icon: '🚗', deviceCount: 2 },
])
const selectedRoom = ref('all')

// State
const temperature = ref(22)
const targetTemperature = ref(21)
const humidity = ref(45)
const energyUsage = ref(12.5)
const activeDevices = ref(24)
const location = ref('Cairo, Egypt')

const lights = reactive([
  { id: 1, name: 'Living Room', isOn: true, brightness: 80 },
  { id: 2, name: 'Kitchen', isOn: false, brightness: 0 },
  { id: 3, name: 'Bedroom', isOn: true, brightness: 40 },
  { id: 4, name: 'Office', isOn: true, brightness: 100 },
])

const doors = reactive([
  { id: 1, name: 'Front Door', isLocked: true },
  { id: 2, name: 'Back Door', isLocked: true },
  { id: 3, name: 'Garage', isLocked: false },
])

const windows = reactive([
  { id: 1, name: 'Living Room', isClosed: true },
  { id: 2, name: 'Bedroom', isClosed: true },
  { id: 3, name: 'Kitchen', isClosed: false },
])

const blinds = reactive([
  { id: 1, name: 'Living Room', room: 'Living Room', icon: '🪟', isOpen: true, position: 75 },
  { id: 2, name: 'Bedroom', room: 'Bedroom', icon: '🪟', isOpen: false, position: 0 },
  { id: 3, name: 'Office', room: 'Office', icon: '🪟', isOpen: true, position: 50 },
])

const alarmStatus = ref<'armed' | 'disarmed'>('armed')

const scenes = reactive([
  { id: 1, name: 'Good Morning', icon: '☀️', active: false },
  { id: 2, name: 'Movie Night', icon: '🎬', active: false },
  { id: 3, name: 'Away', icon: '🚗', active: false },
  { id: 4, name: 'Sleep', icon: '🌙', active: true },
])

const energyData = reactive([
  { hour: '00', usage: 0.5 },
  { hour: '04', usage: 0.3 },
  { hour: '08', usage: 1.2 },
  { hour: '12', usage: 2.1 },
  { hour: '16', usage: 3.5 },
  { hour: '20', usage: 2.8 },
])

const weather = reactive({
  temperature: 28,
  feelsLike: 30,
  condition: 'Sunny',
  icon: '☀️',
  humidity: 45,
  windSpeed: 12,
  uvIndex: 7,
})

const weatherForecasts = reactive([
  { time: 'Now', icon: '☀️', temp: 28 },
  { time: '6PM', icon: '🌤️', temp: 26 },
  { time: '9PM', icon: '🌙', temp: 23 },
  { time: '12AM', icon: '🌙', temp: 21 },
])

const airQuality = reactive({
  aqi: 45,
  status: 'Good',
  pm25: 8,
  pm10: 15,
  co2: 450,
  voc: 120,
  recommendation: 'Air quality is excellent. Keep windows open for fresh air.',
})

const smartPlugs = reactive([
  { id: 1, name: 'Coffee Maker', room: 'Kitchen', icon: '☕', isOn: false, power: 0 },
  { id: 2, name: 'TV', room: 'Living Room', icon: '📺', isOn: true, power: 85 },
  { id: 3, name: 'Washing Machine', room: 'Laundry', icon: '🧺', isOn: false, power: 0 },
  { id: 4, name: 'Charger Station', room: 'Office', icon: '🔌', isOn: true, power: 15 },
])

const speakers = reactive([
  { id: 1, name: 'Living Room Speaker', room: 'Living Room', icon: '🔊', isPlaying: true, volume: 65, currentTrack: 'Now Playing: Relaxing Jazz' },
  { id: 2, name: 'Kitchen Speaker', room: 'Kitchen', icon: '🔊', isPlaying: false, volume: 40 },
  { id: 3, name: 'Bedroom Speaker', room: 'Bedroom', icon: '🔊', isPlaying: false, volume: 30 },
])

const cameras = reactive([
  { id: 1, name: 'Front Door', icon: '📹', isOnline: true, isRecording: true },
  { id: 2, name: 'Backyard', icon: '📹', isOnline: true, isRecording: false },
  { id: 3, name: 'Garage', icon: '📹', isOnline: true, isRecording: true },
  { id: 4, name: 'Living Room', icon: '📹', isOnline: false, isRecording: false },
])

const allDevices = reactive([
  { id: 1, name: 'Living Room Light', type: 'Smart Light', icon: '💡', status: 'online' as const, battery: undefined },
  { id: 2, name: 'Thermostat', type: 'Climate', icon: '🌡️', status: 'online' as const, battery: undefined },
  { id: 3, name: 'Front Door Lock', type: 'Smart Lock', icon: '🔒', status: 'online' as const, battery: 85 },
  { id: 4, name: 'Motion Sensor', type: 'Sensor', icon: '📡', status: 'online' as const, battery: 92 },
  { id: 5, name: 'Kitchen Camera', type: 'Camera', icon: '📹', status: 'offline' as const, battery: undefined },
  { id: 6, name: 'Garage Door', type: 'Door', icon: '🚪', status: 'online' as const, battery: undefined },
])

const automations = reactive([
  {
    id: 1,
    name: 'Good Morning',
    description: 'Turn on lights, adjust temperature, open blinds',
    icon: '☀️',
    trigger: 'Daily at 7:00 AM',
    enabled: true,
    nextRun: 'Tomorrow 7:00 AM',
  },
  {
    id: 2,
    name: 'Away Mode',
    description: 'Lock doors, turn off lights, arm security',
    icon: '🚗',
    trigger: 'When leaving home',
    enabled: true,
    nextRun: 'When triggered',
  },
  {
    id: 3,
    name: 'Sleep Mode',
    description: 'Dim lights, set temperature, close blinds',
    icon: '🌙',
    trigger: 'Daily at 10:00 PM',
    enabled: true,
    nextRun: 'Tonight 10:00 PM',
  },
  {
    id: 4,
    name: 'Energy Save',
    description: 'Turn off unused devices during peak hours',
    icon: '⚡',
    trigger: 'Weekdays 2:00 PM - 6:00 PM',
    enabled: false,
    nextRun: 'Tomorrow 2:00 PM',
  },
])

const voiceAssistant = reactive({
  name: 'Alexa',
  icon: '🎤',
  status: 'Ready',
  isListening: false,
})

const voiceCommands = reactive([
  { text: 'Turn on living room lights', time: '5 minutes ago' },
  { text: 'Set temperature to 22 degrees', time: '1 hour ago' },
  { text: 'What\'s the weather today?', time: '2 hours ago' },
])

const notifications = reactive([
  {
    id: 1,
    type: 'warning' as const,
    title: 'Low Battery',
    message: 'Front door lock battery is at 15%',
    icon: '🔋',
    time: '10 minutes ago',
    read: false,
  },
  {
    id: 2,
    type: 'info' as const,
    title: 'Automation Triggered',
    message: 'Good Morning scene activated',
    icon: '⏰',
    time: '1 hour ago',
    read: false,
  },
  {
    id: 3,
    type: 'success' as const,
    title: 'Device Connected',
    message: 'New smart plug added to Kitchen',
    icon: '✅',
    time: '2 hours ago',
    read: true,
  },
])

const vacuums = reactive([
  {
    id: 1,
    name: 'Living Room Vacuum',
    icon: '🤖',
    status: 'Docked',
    isActive: false,
    battery: 85,
    progress: 0,
    isDocked: true,
  },
  {
    id: 2,
    name: 'Kitchen Robot',
    icon: '🤖',
    status: 'Cleaning',
    isActive: true,
    battery: 72,
    progress: 45,
    isDocked: false,
  },
])

const recentActivities = reactive([
  { time: '2 min ago', action: 'Living Room lights turned on', icon: '💡' },
  { time: '15 min ago', action: 'Temperature set to 21°C', icon: '🌡️' },
  { time: '1 hour ago', action: 'Front door locked', icon: '🔒' },
  { time: '2 hours ago', action: 'Scene "Sleep" activated', icon: '🌙' },
  { time: '3 hours ago', action: 'Blinds opened in Living Room', icon: '🪟' },
  { time: '4 hours ago', action: 'Camera recording started', icon: '📹' },
])

// Methods
const selectRoom = (roomId: string) => {
  selectedRoom.value = roomId
}

const toggleLight = (id: number) => {
  const light = lights.find(l => l.id === id)
  if (light) {
    light.isOn = !light.isOn
    if (!light.isOn) light.brightness = 0
  }
}

const updateBrightness = (id: number, brightness: number) => {
  const light = lights.find(l => l.id === id)
  if (light) {
    light.brightness = brightness
    light.isOn = brightness > 0
  }
}

const updateClimate = (data: { temperature?: number }) => {
  if (data.temperature !== undefined) {
    targetTemperature.value = data.temperature
  }
}

const toggleSecurity = (type: 'door' | 'window' | 'alarm', id: number) => {
  if (type === 'door') {
    const door = doors.find(d => d.id === id)
    if (door) door.isLocked = !door.isLocked
  } else if (type === 'window') {
    const window = windows.find(w => w.id === id)
    if (window) window.isClosed = !window.isClosed
  } else if (type === 'alarm') {
    alarmStatus.value = alarmStatus.value === 'armed' ? 'disarmed' : 'armed'
  }
}

const toggleBlind = (id: number) => {
  const blind = blinds.find(b => b.id === id)
  if (blind) {
    blind.isOpen = !blind.isOpen
    if (!blind.isOpen) blind.position = 0
  }
}

const updateBlindPosition = (id: number, position: number) => {
  const blind = blinds.find(b => b.id === id)
  if (blind) {
    blind.position = position
    blind.isOpen = position > 0
  }
}

const activateScene = (id: number) => {
  scenes.forEach(s => s.active = s.id === id)
}

const togglePlug = (id: number) => {
  const plug = smartPlugs.find(p => p.id === id)
  if (plug) {
    plug.isOn = !plug.isOn
    plug.power = plug.isOn ? Math.floor(Math.random() * 100) : 0
  }
}

const updateVolume = (id: number, volume: number) => {
  const speaker = speakers.find(s => s.id === id)
  if (speaker) {
    speaker.volume = volume
    speaker.isPlaying = volume > 0
  }
}

const selectCamera = (id: number) => {
  // Handle camera selection
  console.log('Selected camera:', id)
}

const toggleAutomation = (id: number) => {
  const automation = automations.find(a => a.id === id)
  if (automation) {
    automation.enabled = !automation.enabled
  }
}

const addAutomation = () => {
  // Handle adding new automation
  console.log('Add automation')
}

const toggleVoiceListening = () => {
  voiceAssistant.isListening = !voiceAssistant.isListening
}

const dismissNotification = (id: number) => {
  const index = notifications.findIndex(n => n.id === id)
  if (index > -1) {
    notifications.splice(index, 1)
  }
}

const markNotificationRead = (id: number) => {
  const notification = notifications.find(n => n.id === id)
  if (notification) {
    notification.read = true
  }
}

const startVacuum = (id: number) => {
  const vacuum = vacuums.find(v => v.id === id)
  if (vacuum) {
    vacuum.isActive = true
    vacuum.isDocked = false
    vacuum.status = 'Cleaning'
    vacuum.progress = 0
  }
}

const stopVacuum = (id: number) => {
  const vacuum = vacuums.find(v => v.id === id)
  if (vacuum) {
    vacuum.isActive = false
    vacuum.status = 'Stopped'
    vacuum.progress = 0
  }
}

const returnVacuumToDock = (id: number) => {
  const vacuum = vacuums.find(v => v.id === id)
  if (vacuum) {
    vacuum.isActive = false
    vacuum.isDocked = true
    vacuum.status = 'Returning to Dock'
    setTimeout(() => {
      vacuum.status = 'Docked'
      vacuum.progress = 0
    }, 2000)
  }
}

// Calendar & Schedule
const calendarEvents = reactive({
  today: [
    { id: 1, title: 'Team Meeting', time: '10:00 AM', location: 'Conference Room', timeRemaining: 'in 2 hours', color: 'bg-blue-500' },
    { id: 2, title: 'Lunch', time: '12:30 PM', location: 'Restaurant', timeRemaining: 'in 4 hours', color: 'bg-green-500' },
    { id: 3, title: 'Gym', time: '6:00 PM', location: 'Fitness Center', timeRemaining: 'in 10 hours', color: 'bg-purple-500' },
  ],
  upcoming: [
    { id: 1, title: 'Dentist Appointment', time: '2:00 PM', date: 'Tomorrow', day: '15' },
    { id: 2, title: 'Family Dinner', time: '7:00 PM', date: 'Friday', day: '17' },
  ],
})

// Motion Sensors
const motionSensors = reactive([
  { id: 1, name: 'Living Room Sensor', location: 'Living Room', icon: '📡', isActive: true, lastTriggered: '2 min ago', sensitivity: 75 },
  { id: 2, name: 'Kitchen Sensor', location: 'Kitchen', icon: '📡', isActive: false, lastTriggered: '15 min ago', sensitivity: 60 },
  { id: 3, name: 'Front Door Sensor', location: 'Entryway', icon: '📡', isActive: true, lastTriggered: '30 sec ago', sensitivity: 90 },
])

const roomOccupancy = reactive([
  { name: 'Living Room', icon: '🛋️', occupied: true },
  { name: 'Kitchen', icon: '🍳', occupied: false },
  { name: 'Bedroom', icon: '🛏️', occupied: true },
  { name: 'Office', icon: '💼', occupied: false },
])

// Smart Locks
const smartLocks = reactive([
  {
    id: 1,
    name: 'Front Door Lock',
    location: 'Front Door',
    icon: '🔒',
    isLocked: true,
    battery: 85,
    accessCodes: [
      { id: 1, name: 'Master Code', icon: '👤', active: true },
      { id: 2, name: 'Guest Code', icon: '👥', active: true },
      { id: 3, name: 'Cleaning Service', icon: '🧹', active: false },
    ],
  },
  {
    id: 2,
    name: 'Back Door Lock',
    location: 'Back Door',
    icon: '🔒',
    isLocked: true,
    battery: 92,
    accessCodes: [
      { id: 1, name: 'Master Code', icon: '👤', active: true },
    ],
  },
])

// Laundry
const washer = reactive({
  name: 'Washing Machine',
  icon: '🧺',
  status: 'Ready',
  isRunning: false,
  progress: 0,
  timeRemaining: '45 min',
  cycle: 'Normal',
})

const dryer = reactive({
  name: 'Dryer',
  icon: '🔥',
  status: 'Ready',
  isRunning: false,
  progress: 0,
  timeRemaining: '30 min',
  temperature: 'Medium',
})

// Irrigation
const irrigationZones = reactive([
  { id: 1, name: 'Front Lawn', location: 'Front Yard', icon: '🌱', isActive: false, duration: 20, nextRun: 'Tomorrow 6:00 AM', moistureLevel: 45, waterUsage: 25 },
  { id: 2, name: 'Back Garden', location: 'Back Yard', icon: '🌿', isActive: true, duration: 15, nextRun: 'Today 8:00 PM', moistureLevel: 60, waterUsage: 18 },
  { id: 3, name: 'Flower Beds', location: 'Side Yard', icon: '🌸', isActive: false, duration: 10, nextRun: 'Tomorrow 7:00 AM', moistureLevel: 55, waterUsage: 12 },
])

// Safety Sensors
const safetySensors = reactive([
  { id: 1, name: 'Smoke Detector', location: 'Living Room', icon: '🔥', type: 'smoke' as const, status: 'normal' as const, statusText: 'Normal', lastTest: '1 week ago', battery: 95, alert: false },
  { id: 2, name: 'CO Detector', location: 'Kitchen', icon: '⚠️', type: 'co' as const, status: 'normal' as const, statusText: 'Normal', lastTest: '1 week ago', battery: 88, alert: false },
  { id: 3, name: 'Water Leak Sensor', location: 'Basement', icon: '💧', type: 'water' as const, status: 'normal' as const, statusText: 'Dry', lastTest: '2 days ago', battery: 75, alert: false },
  { id: 4, name: 'Gas Detector', location: 'Garage', icon: '⛽', type: 'gas' as const, status: 'normal' as const, statusText: 'Normal', lastTest: '3 days ago', battery: 90, alert: false },
])

// Media
const tv = reactive({
  name: 'Living Room TV',
  isOn: true,
  volume: 65,
  currentChannel: 'HDMI 1',
})

const musicPlayer = reactive({
  name: 'Living Room Speaker',
  isPlaying: true,
  volume: 55,
  currentTrack: 'Relaxing Jazz Playlist',
})

const quickChannels = ['HDMI 1', 'HDMI 2', 'Netflix', 'YouTube']

// Pet Care
const petFeeder = reactive({
  id: 1,
  name: 'Auto Feeder',
  petName: 'Max',
  icon: '🍖',
  isFull: true,
  foodLevel: 75,
  nextMeal: '6:00 PM',
})

const petCamera = reactive({
  id: 1,
  name: 'Pet Camera',
  petName: 'Max',
  icon: '📹',
  isOnline: true,
  motionDetected: false,
})

const petActivity = reactive([
  { id: 1, icon: '🍖', description: 'Food dispensed', time: '30 min ago' },
  { id: 2, icon: '📹', description: 'Motion detected', time: '2 hours ago' },
])

// Device Groups
const deviceGroups = reactive([
  {
    id: 1,
    name: 'All Lights',
    icon: '💡',
    devices: [
      { id: 1, name: 'Living Room', icon: '💡', isOn: true },
      { id: 2, name: 'Kitchen', icon: '💡', isOn: false },
      { id: 3, name: 'Bedroom', icon: '💡', isOn: true },
    ],
  },
  {
    id: 2,
    name: 'Security Group',
    icon: '🔒',
    devices: [
      { id: 1, name: 'Front Door', icon: '🔒', isOn: true },
      { id: 2, name: 'Alarm System', icon: '🚨', isOn: true },
      { id: 3, name: 'Cameras', icon: '📹', isOn: true },
    ],
  },
])

// Maintenance
const maintenanceItems = reactive({
  upcoming: [
    { id: 1, title: 'Replace Air Filter', description: 'HVAC filter needs replacement', icon: '🌬️', location: 'HVAC System', dueDate: 'In 3 days', urgency: 'medium' as const },
    { id: 2, title: 'Clean Gutters', description: 'Quarterly gutter cleaning', icon: '🏠', location: 'Exterior', dueDate: 'Next week', urgency: 'low' as const },
    { id: 3, title: 'Test Smoke Detectors', description: 'Monthly battery test', icon: '🔥', location: 'All Rooms', dueDate: 'In 5 days', urgency: 'high' as const },
  ],
  completed: [
    { id: 1, title: 'Water Heater Inspection', completedDate: '2 weeks ago' },
    { id: 2, title: 'Sprinkler System Check', completedDate: '1 month ago' },
  ],
})

// Event Handlers
const handleLock = (id: number) => {
  const lock = smartLocks.find(l => l.id === id)
  if (lock) lock.isLocked = true
}

const handleUnlock = (id: number) => {
  const lock = smartLocks.find(l => l.id === id)
  if (lock) lock.isLocked = false
}

const handleLaundryStart = (type: 'washer' | 'dryer') => {
  if (type === 'washer') {
    washer.isRunning = true
    washer.status = 'Running'
    washer.progress = 0
  } else {
    dryer.isRunning = true
    dryer.status = 'Running'
    dryer.progress = 0
  }
}

const handleLaundryStop = (type: 'washer' | 'dryer') => {
  if (type === 'washer') {
    washer.isRunning = false
    washer.status = 'Stopped'
  } else {
    dryer.isRunning = false
    dryer.status = 'Stopped'
  }
}

const handleIrrigationStart = (id: number) => {
  const zone = irrigationZones.find(z => z.id === id)
  if (zone) zone.isActive = true
}

const handleIrrigationStop = (id: number) => {
  const zone = irrigationZones.find(z => z.id === id)
  if (zone) zone.isActive = false
}

const handleIrrigationSchedule = (id: number) => {
  console.log('Schedule irrigation for zone:', id)
}

const toggleTV = () => {
  tv.isOn = !tv.isOn
}

const changeChannel = (channel: string) => {
  tv.currentChannel = channel
}

const updateTVVolume = (volume: number) => {
  tv.volume = volume
}

const handleMusicControl = (action: 'play-pause' | 'next' | 'previous') => {
  if (action === 'play-pause') {
    musicPlayer.isPlaying = !musicPlayer.isPlaying
  }
}

const updateMusicVolume = (volume: number) => {
  musicPlayer.volume = volume
}

const handlePetFeed = (id: number) => {
  petFeeder.foodLevel = Math.max(0, petFeeder.foodLevel - 25)
}

const handlePetCameraView = (id: number) => {
  console.log('View pet camera:', id)
}

const toggleDeviceGroup = (id: number) => {
  const group = deviceGroups.find(g => g.id === id)
  if (group) {
    const allOn = group.devices.every(d => d.isOn)
    group.devices.forEach(device => {
      device.isOn = !allOn
    })
  }
}

const editDeviceGroup = (id: number) => {
  console.log('Edit device group:', id)
}

const handleMaintenanceComplete = (id: number) => {
  const item = maintenanceItems.upcoming.find(i => i.id === id)
  if (item) {
    maintenanceItems.completed.push({
      id: Date.now(),
      title: item.title,
      completedDate: 'Today',
    })
    const index = maintenanceItems.upcoming.findIndex(i => i.id === id)
    if (index > -1) maintenanceItems.upcoming.splice(index, 1)
  }
}

const handleMaintenanceSnooze = (id: number) => {
  console.log('Snooze maintenance:', id)
}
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

# Home Kit - Smart Home Automation Dashboard

A modern, responsive smart home assistant dashboard built with Nuxt 4, Vue 3, TypeScript, and Tailwind CSS. It provides a comprehensive control center for lights, climate, security, energy analytics, scenes, and many advanced devices with a sleek glassmorphism UI.

## Tech Stack
- Nuxt 4 (Vue 3, Vite)
- TypeScript
- Tailwind CSS v4

## Getting Started

### 1) Install dependencies
```bash
# yarn (recommended)
yarn install

# or npm
npm install
```

### 2) Run the dev server
```bash
yarn dev
# http://localhost:3000
```

### 3) Build and preview
```bash
yarn build
yarn preview
```

## Scripts
- `yarn dev` - Start development server
- `yarn build` - Production build
- `yarn preview` - Preview the production build
- `yarn generate` - Generate a static site (if needed)

## Project Structure
```text
app/
  app.vue
  assets/css/main.css        # Tailwind + custom styles
  components/                # Reusable UI components
  pages/
    index.vue                # Main dashboard with tabs and layout
nuxt.config.ts               # Nuxt config (Tailwind via @tailwindcss/vite)
```

## Major Features
- Beautiful dark UI with gradients, glass cards, animations
- Modular widgets and device panels
- Responsive layout (desktop/tablet/mobile)
- Type-safe props and events across components

### Dashboard Tabs
- Overview: Lights, Climate, Security, Blinds, Weather, Energy, Scenes, Voice assistant
- Devices: Smart devices, Device health, Vacuum/Robots
- Security: Security panel, Camera feeds
- Automation: Automations list and controls
- Analytics: Energy usage + Air quality + Recent activity + Maintenance reminders
- Schedule: Calendar, Motion sensors/occupancy, Laundry, Irrigation
- Safety: Safety sensors (smoke/CO/leak/gas), Smart locks
- Media: TV control, Music player, Pet care, Device groups
- Rooms: Browse rooms, device counts, quick status

### Key Components (samples)
- `LightsControl.vue` - Toggle lights, adjust brightness, all-on/all-off
- `ClimateControl.vue` - Current/target temperature, modes, slider
- `SecurityPanel.vue` - Alarm toggle, doors/windows state
- `BlindsControl.vue` - Open/close, position slider
- `QuickScenes.vue` - One-click scenes (Good Morning, Movie Night, etc.)
- `EnergyUsage.vue` - Bar chart with tooltips, dynamic stats, cost estimate
- `AirQualityMonitor.vue` - AQI gauge, PM2.5/PM10/CO2/VOC metrics
- `CameraFeeds.vue` - Camera tiles with online/recording state
- `DeviceHealth.vue` - System status, online/offline counts, batteries
- `SmartDevices.vue` - Smart plugs + speakers (volume, playback state)
- `VacuumControl.vue` - Start/stop, progress, dock
- `AutomationsPanel.vue` - Enable/disable automations, triggers, next-run
- `WeatherWidget.vue` - Current conditions, forecast, UV, wind
- `NotificationsPanel.vue` - Teleported overlay with list, badges, dismiss/read

## Styling
- Tailwind v4 enabled via `@tailwindcss/vite` (configured in `nuxt.config.ts`)
- Global styles in `app/assets/css/main.css`:
  - Custom animations (float, pulse-glow, fade-in, slide-in-right)
  - Glassmorphism utilities
  - Gradient text
  - Custom scrollbars

## Customization
- Modify tabs/components in `app/pages/index.vue`
- Tweak colors and animations in `app/assets/css/main.css`
- Extend Tailwind classes directly in templates
- Replace demo data (arrays/reactive state) with your APIs/devices

## Notes
- This project currently uses in-memory demo data for interactions and visuals.
- Replace emit handlers and state with real APIs (Home Assistant, MQTT, ESPHome, etc.) to integrate with your devices.

## License
This project is provided as-is for personal and educational use.

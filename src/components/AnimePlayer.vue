<script setup lang="ts">
import { ref, onMounted, onUnmounted, computed, watch } from 'vue'
import { 
  Play, 
  Pause, 
  Volume2, 
  VolumeX, 
  Maximize, 
  Minimize, 
  Settings, 
  SkipBack, 
  SkipForward,
  ChevronRight,
  ChevronLeft,
  RotateCcw,
  RotateCw
} from 'lucide-vue-next'

const props = defineProps<{
  videoUrl: string
}>()

const emit = defineEmits(['next-episode', 'prev-episode'])

// Refs
const videoRef = ref<HTMLVideoElement | null>(null)
const previewVideoRef = ref<HTMLVideoElement | null>(null)
const tooltipVideoRef = ref<HTMLVideoElement | null>(null)
const containerRef = ref<HTMLDivElement | null>(null)
const progressBarRef = ref<HTMLDivElement | null>(null)

// State
const isPlaying = ref(false)
const currentTime = ref(0)
const duration = ref(0)
const volume = ref(1)
const isMuted = ref(false)
const playbackRate = ref(1)
const isFullscreen = ref(false)
const showControls = ref(true)
const isScrubbing = ref(false)
const scrubTime = ref(0)
const scrubPosition = ref(0)
const showSettings = ref(false)
const isLongPressing = ref(false)
const lastClickTime = ref(0)
const showSeekFeedback = ref<'left' | 'right' | null>(null)
const videoError = ref<string | null>(null)

let controlsTimeout: number | null = null
let longPressTimeout: number | null = null

// Computed
const progressPercent = computed(() => (currentTime.value / duration.value) * 100 || 0)
const scrubPercent = computed(() => (scrubTime.value / duration.value) * 100 || 0)

const formatTime = (seconds: number) => {
  const h = Math.floor(seconds / 3600)
  const m = Math.floor((seconds % 3600) / 60)
  const s = Math.floor(seconds % 60)
  if (h > 0) return `${h}:${m.toString().padStart(2, '0')}:${s.toString().padStart(2, '0')}`
  return `${m}:${s.toString().padStart(2, '0')}`
}

// Methods
const togglePlay = () => {
  if (!videoRef.value) return
  if (videoRef.value.paused) {
    videoRef.value.play()
    isPlaying.value = true
  } else {
    videoRef.value.pause()
    isPlaying.value = false
  }
}

const toggleMute = () => {
  if (!videoRef.value) return
  isMuted.value = !isMuted.value
  videoRef.value.muted = isMuted.value
}

const handleVolumeChange = (e: Event) => {
  const val = parseFloat((e.target as HTMLInputElement).value)
  volume.value = val
  if (videoRef.value) {
    videoRef.value.volume = val
    isMuted.value = val === 0
    videoRef.value.muted = isMuted.value
  }
}

const toggleFullscreen = () => {
  if (!containerRef.value) return
  if (!document.fullscreenElement) {
    containerRef.value.requestFullscreen()
    isFullscreen.value = true
  } else {
    document.exitFullscreen()
    isFullscreen.value = false
  }
}

const handleTimeUpdate = () => {
  if (!videoRef.value || isScrubbing.value) return
  currentTime.value = videoRef.value.currentTime
}

const handleLoadedMetadata = () => {
  if (!videoRef.value) return
  duration.value = videoRef.value.duration
}

const seek = (time: number) => {
  if (!videoRef.value) return
  videoRef.value.currentTime = Math.max(0, Math.min(time, duration.value))
  currentTime.value = videoRef.value.currentTime
}

const handleProgressBarClick = (e: MouseEvent) => {
  if (!progressBarRef.value) return
  const rect = progressBarRef.value.getBoundingClientRect()
  const pos = (e.clientX - rect.left) / rect.width
  seek(pos * duration.value)
}

const handleScrubMove = (e: MouseEvent) => {
  if (!progressBarRef.value) return
  const rect = progressBarRef.value.getBoundingClientRect()
  const pos = Math.max(0, Math.min(1, (e.clientX - rect.left) / rect.width))
  scrubPosition.value = e.clientX - rect.left
  scrubTime.value = pos * duration.value
  
  if (previewVideoRef.value) {
    previewVideoRef.value.currentTime = scrubTime.value
  }
  if (tooltipVideoRef.value) {
    tooltipVideoRef.value.currentTime = scrubTime.value
  }
}

const startScrubbing = (e: MouseEvent) => {
  isScrubbing.value = true
  handleScrubMove(e)
  window.addEventListener('mousemove', handleScrubMove)
  window.addEventListener('mouseup', stopScrubbing)
}

const stopScrubbing = (e: MouseEvent) => {
  if (isScrubbing.value) {
    handleProgressBarClick(e)
    isScrubbing.value = false
    window.removeEventListener('mousemove', handleScrubMove)
    window.removeEventListener('mouseup', stopScrubbing)
  }
}

const resetControlsTimeout = () => {
  if (!showControls.value) showControls.value = true
  
  if (controlsTimeout) clearTimeout(controlsTimeout)
  
  if (isPlaying.value && !showSettings.value && !isScrubbing.value) {
    controlsTimeout = window.setTimeout(() => {
      showControls.value = false
    }, 3000)
  }
}

const handleDoubleClick = (e: MouseEvent) => {
  if (!containerRef.value) return
  const rect = containerRef.value.getBoundingClientRect()
  const x = e.clientX - rect.left
  const isRight = x > rect.width / 2
  
  if (isRight) {
    seek(currentTime.value + 10)
    showSeekFeedback.value = 'right'
  } else {
    seek(currentTime.value - 10)
    showSeekFeedback.value = 'left'
  }
  
  setTimeout(() => {
    showSeekFeedback.value = null
  }, 500)
}

const handleMouseDown = (e: MouseEvent) => {
  // Only handle left click
  if (e.button !== 0) return
  
  longPressTimeout = window.setTimeout(() => {
    if (videoRef.value) {
      videoRef.value.playbackRate = 2
      isLongPressing.value = true
    }
  }, 500)
}

const handleMouseUp = () => {
  if (longPressTimeout) clearTimeout(longPressTimeout)
  if (isLongPressing.value) {
    if (videoRef.value) {
      videoRef.value.playbackRate = playbackRate.value
    }
    isLongPressing.value = false
  }
}

const handleVideoError = (e: Event) => {
  const video = e.target as HTMLVideoElement
  if (video.error) {
    videoError.value = `Video Error: ${video.error.message || 'Unknown error'}`
    console.error('Video Error:', video.error)
  }
}

const handleMouseLeave = () => {
  if (isPlaying.value && !showSettings.value && !isScrubbing.value) {
    showControls.value = false
  }
}

const setPlaybackRate = (rate: number) => {
  playbackRate.value = rate
  if (videoRef.value) {
    videoRef.value.playbackRate = rate
  }
  showSettings.value = false
}

// Lifecycle
onMounted(() => {
  document.addEventListener('fullscreenchange', () => {
    isFullscreen.value = !!document.fullscreenElement
  })
  resetControlsTimeout()
})

onUnmounted(() => {
  if (controlsTimeout) clearTimeout(controlsTimeout)
  if (longPressTimeout) clearTimeout(longPressTimeout)
})

watch(isPlaying, (newVal) => {
  if (newVal) resetControlsTimeout()
  else showControls.value = true
})
</script>

<template>
  <div 
    ref="containerRef"
    class="relative group w-full h-full bg-black select-none overflow-hidden flex items-center justify-center"
    :class="[
      !showControls && isPlaying ? 'cursor-none' : 'cursor-auto',
      isFullscreen ? 'fixed inset-0 z-[9999]' : ''
    ]"
    @mousemove="resetControlsTimeout"
    @mouseleave="handleMouseLeave"
    @mousedown="handleMouseDown"
    @mouseup="handleMouseUp"
    @dblclick="handleDoubleClick"
  >
    <!-- Video Element -->
    <video
      ref="videoRef"
      class="w-full h-full object-contain"
      :src="videoUrl"
      @timeupdate="handleTimeUpdate"
      @loadedmetadata="handleLoadedMetadata"
      @error="handleVideoError"
      @click="togglePlay"
      @play="isPlaying = true"
      @pause="isPlaying = false"
      crossorigin="anonymous"
    ></video>

    <!-- Error Overlay -->
    <div 
      v-if="videoError"
      class="absolute inset-0 flex flex-col items-center justify-center bg-neutral-900/90 z-50 p-6 text-center"
    >
      <div class="bg-red-500/20 p-4 rounded-full mb-4">
        <VolumeX class="w-12 h-12 text-red-500" />
      </div>
      <h3 class="text-xl font-bold mb-2">Playback Error</h3>
      <p class="text-neutral-400 max-w-xs mb-6">{{ videoError }}</p>
      <button 
        @click="videoError = null; videoRef?.load()"
        class="px-6 py-2 bg-white text-black font-bold rounded-full hover:bg-neutral-200 transition-colors"
      >
        Retry
      </button>
    </div>

    <!-- Hidden Preview Video -->
    <video
      ref="previewVideoRef"
      class="hidden"
      :src="videoUrl"
      muted
      preload="auto"
      crossorigin="anonymous"
    ></video>

    <!-- Overlay UI -->
    <div 
      class="absolute inset-0 flex flex-col justify-between transition-opacity duration-300 pointer-events-none"
      :class="{ 'opacity-100': showControls, 'opacity-0': !showControls }"
    >
      <!-- Top Bar -->
      <div class="p-6 bg-gradient-to-b from-black/80 to-transparent pointer-events-auto">
        <div class="flex items-center justify-between">
          <div class="flex items-center gap-4">
            <button 
              class="p-2 hover:bg-white/10 rounded-full transition-colors"
              @click="emit('prev-episode')"
            >
              <SkipBack class="w-6 h-6 text-white" />
            </button>
            <h2 class="text-lg font-medium text-white truncate max-w-md">Big Buck Bunny - Episode 1</h2>
          </div>
          <div class="flex items-center gap-4">
            <button 
              class="p-2 hover:bg-white/10 rounded-full transition-colors"
              @click="emit('next-episode')"
            >
              <SkipForward class="w-6 h-6 text-white" />
            </button>
          </div>
        </div>
      </div>

      <!-- Center Play/Pause Indicator (Large) -->
      <div class="absolute inset-0 flex items-center justify-center">
        <div 
          v-if="isLongPressing"
          class="px-4 py-2 bg-black/60 backdrop-blur-md rounded-full border border-white/20 text-white font-bold animate-pulse"
        >
          2x Speed
        </div>
        
        <!-- Seek Feedback -->
        <div v-if="showSeekFeedback === 'left'" class="flex flex-col items-center animate-ping">
          <RotateCcw class="w-12 h-12 text-white" />
          <span class="text-white font-bold mt-2">-10s</span>
        </div>
        <div v-if="showSeekFeedback === 'right'" class="flex flex-col items-center animate-ping">
          <RotateCw class="w-12 h-12 text-white" />
          <span class="text-white font-bold mt-2">+10s</span>
        </div>
      </div>

      <!-- Bottom Controls -->
      <div class="p-6 bg-gradient-to-t from-black/80 to-transparent pointer-events-auto">
        <!-- Progress Bar -->
        <div 
          ref="progressBarRef"
          class="relative h-1.5 w-full bg-white/20 rounded-full mb-6 cursor-pointer group/progress transition-all duration-300 hover:h-2.5"
          @mousedown="startScrubbing"
        >
          <!-- Buffered (Mock) -->
          <div class="absolute h-full bg-white/10 rounded-full" style="width: 80%"></div>
          
          <!-- Current Progress -->
          <div 
            class="absolute h-full bg-red-600 rounded-full flex items-center justify-end transition-[width] duration-200 ease-out"
            :style="{ width: progressPercent + '%' }"
            :class="{ 'transition-none': isScrubbing }"
          >
            <div class="w-4 h-4 bg-red-600 rounded-full scale-0 group-hover/progress:scale-100 transition-transform shadow-lg border-2 border-white"></div>
          </div>

          <!-- Scrub Preview -->
          <div 
            v-if="isScrubbing || showControls"
            class="absolute bottom-full mb-4 transform -translate-x-1/2 pointer-events-none opacity-0 group-hover/progress:opacity-100 transition-opacity"
            :style="{ left: scrubPosition + 'px' }"
          >
            <div class="w-48 aspect-video bg-neutral-900 rounded-lg border-2 border-white/20 overflow-hidden shadow-2xl">
              <video
                class="w-full h-full object-cover"
                :src="videoUrl"
                ref="tooltipVideoRef"
                muted
                preload="auto"
                crossorigin="anonymous"
              ></video>
              <div class="absolute bottom-0 left-0 right-0 bg-black/60 text-white text-xs py-1 text-center font-mono">
                {{ formatTime(scrubTime) }}
              </div>
            </div>
          </div>
        </div>

        <!-- Control Buttons -->
        <div class="flex items-center justify-between">
          <div class="flex items-center gap-6">
            <button @click="togglePlay" class="text-white hover:text-red-500 transition-colors">
              <Play v-if="!isPlaying" class="w-8 h-8 fill-current" />
              <Pause v-else class="w-8 h-8 fill-current" />
            </button>

            <div class="flex items-center gap-3 group/volume">
              <button @click="toggleMute" class="text-white hover:text-red-500 transition-colors">
                <Volume2 v-if="!isMuted && volume > 0.5" class="w-6 h-6" />
                <VolumeX v-else-if="isMuted || volume === 0" class="w-6 h-6" />
                <Volume2 v-else class="w-6 h-6 opacity-70" />
              </button>
              <input 
                type="range" 
                min="0" 
                max="1" 
                step="0.01" 
                :value="volume"
                @input="handleVolumeChange"
                class="w-0 group-hover/volume:w-24 transition-all duration-500 accent-red-600 h-1 bg-white/20 rounded-full appearance-none cursor-pointer"
              />
            </div>

            <div class="text-white font-mono text-sm">
              <span>{{ formatTime(currentTime) }}</span>
              <span class="mx-1 text-white/40">/</span>
              <span class="text-white/60">{{ formatTime(duration) }}</span>
            </div>
          </div>

          <div class="flex items-center gap-6 relative">
            <!-- Settings Menu -->
            <div v-if="showSettings" class="absolute bottom-full right-0 mb-4 w-48 bg-neutral-900/95 backdrop-blur-md rounded-xl border border-white/10 overflow-hidden shadow-2xl">
              <div class="p-2 border-b border-white/5 text-xs font-bold text-neutral-500 uppercase tracking-wider px-4 py-3">
                Playback Speed
              </div>
              <div class="flex flex-col">
                <button 
                  v-for="rate in [0.2, 0.5, 1, 1.5, 2, 3]" 
                  :key="rate"
                  @click="setPlaybackRate(rate)"
                  class="px-4 py-2 text-left text-sm hover:bg-white/10 transition-colors flex items-center justify-between"
                  :class="{ 'text-red-500 font-bold': playbackRate === rate, 'text-white': playbackRate !== rate }"
                >
                  {{ rate }}x
                  <div v-if="playbackRate === rate" class="w-1.5 h-1.5 bg-red-500 rounded-full"></div>
                </button>
              </div>
            </div>

            <button 
              @click="showSettings = !showSettings" 
              class="text-white hover:text-red-500 transition-colors"
              :class="{ 'text-red-500': showSettings }"
            >
              <Settings class="w-6 h-6" />
            </button>

            <button @click="toggleFullscreen" class="text-white hover:text-red-500 transition-colors">
              <Maximize v-if="!isFullscreen" class="w-6 h-6" />
              <Minimize v-else class="w-6 h-6" />
            </button>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
/* Custom range input styling */
input[type="range"]::-webkit-slider-thumb {
  -webkit-appearance: none;
  height: 12px;
  width: 12px;
  border-radius: 50%;
  background: white;
  cursor: pointer;
}

.animate-ping {
  animation: ping 0.5s cubic-bezier(0, 0, 0.2, 1) infinite;
}

@keyframes ping {
  75%, 100% {
    transform: scale(2);
    opacity: 0;
  }
}
</style>

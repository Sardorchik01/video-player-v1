<script setup lang="ts">
import AnimePlayer from './components/AnimePlayer.vue'

const handleNextEpisode = () => {
  console.log('Next episode requested')
}

const handlePrevEpisode = () => {
  console.log('Previous episode requested')
}
</script>

<template>
  <div class="min-h-screen bg-neutral-950 text-white flex flex-col items-center justify-center p-0 sm:p-4">
    <div class="w-full max-w-6xl aspect-video sm:rounded-xl overflow-hidden shadow-2xl border-0 sm:border border-neutral-800 bg-black">
      <AnimePlayer 
        video-url="https://vjs.zencdn.net/v/oceans.mp4"
        @next-episode="handleNextEpisode"
        @prev-episode="handlePrevEpisode"
      />
    </div>
    
    <div class="mt-8 px-6 text-center max-w-2xl">
      <h1 class="text-2xl sm:text-3xl font-bold mb-2">Big Buck Bunny</h1>
      <p class="text-neutral-400 text-sm sm:text-base">
        A large, lovable rabbit is forced to take action against three bullying squirrels who are determined to ruin his peaceful day.
      </p>
    </div>
  </div>
</template>

<style>
body {
  margin: 0;
  overflow: hidden;
}
</style>

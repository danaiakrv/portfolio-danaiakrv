<template>
  <div
    class="retro-window border-4 border-rose-200"
    :class="isLight ? 'bg-[#FF698C] text-rose-100' : 'bg-[#2a1b2e]/95 text-rose-100'"
  >
    <div
      class="flex items-center justify-between border-b-4 border-rose-200 px-4 py-2"
      :class="isLight ? 'bg-rose-100' : 'bg-[#FF698C]'"
    >
      <span
        class="pixelify-sans-pxlfont text-sm md:text-lg font-bold tracking-wider"
        :class="isLight ? 'text-[#FF698C]' : 'text-rose-100'"
      >
        {{ title }}
      </span>
      <div class="flex gap-2">
        <span
          class="w-5 h-5 flex items-center justify-center font-bold text-xs border-2 border-[#2a1b2e] select-none"
          :class="isLight ? 'bg-[#FF698C] text-rose-100' : 'bg-rose-100 text-[#FF698C]'"
        >
          _
        </span>
        <span
          class="w-5 h-5 flex items-center justify-center font-bold text-xs border-2 border-[#2a1b2e] select-none"
          :class="isLight ? 'bg-[#FF698C] text-rose-100' : 'bg-rose-100 text-[#FF698C]'"
        >
          ❐
        </span>
        <span
          class="w-5 h-5 flex items-center justify-center font-bold text-xs border-2 border-[#2a1b2e] select-none"
          :class="isLight ? 'bg-[#FF698C] text-rose-100' : 'bg-rose-100 text-[#FF698C]'"
        >
          ×
        </span>
      </div>
    </div>

    <div>
      <slot />
    </div>
  </div>
</template>

<script setup>
import { computed } from 'vue'

const props = defineProps({
  title: {
    type: String,
    default: 'danai_portfolio.exe',
  },
  color: {
    type: String,
    default: 'dark',
    validator: (value) => ['dark', 'light'].includes(value),
  },
})

const isLight = computed(() => props.color === 'light')
</script>

<style scoped>
.retro-window {
  box-shadow:
    inset 4px 4px 0px rgba(255, 255, 255, 0.25),
    inset -4px -4px 0px rgba(0, 0, 0, 0.35),
    8px 8px 0px #FF698C;
}
</style>
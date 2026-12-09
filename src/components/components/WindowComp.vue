<template>
  <div
    class="border-4"
    :class="isLight ? 'retro-window-dark bg-darkpink text-lightrose border-[#eb6081]' : 'retro-window-light bg-darkblack/95 text-lightrose border-[#FFB0BD]'"
  >
    <div
      class="flex items-center justify-between border-b-4 px-4 py-2"
      :class="isLight ? 'bg-lightrose border-darkpink' : 'bg-darkpink border-rose-200'"
    >
      <span
        class="pixelify-sans-pxlfont text-sm md:text-lg font-bold tracking-wider"
        :class="isLight ? 'text-darkpink' : 'text-lightrose'"
      >
        {{ title }}
      </span>
      <div class="flex gap-2">
        <span
          class="w-5 h-5 flex items-center justify-center font-bold text-xs border-2 border-darkblack select-none"
          :class="isLight ? 'bg-darkpink text-lightrose' : 'bg-lightrose text-darkpink'"
        >
          _
        </span>
        <span
          class="w-5 h-5 flex items-center justify-center font-bold text-xs border-2 border-darkblack select-none"
          :class="isLight ? 'bg-darkpink text-lightrose' : 'bg-lightrose text-darkpink'"
        >
          ❐
        </span>
        <span
          class="w-5 h-5 flex items-center justify-center font-bold text-xs border-2 border-darkblack select-none"
          :class="isLight ? 'bg-darkpink text-lightrose' : 'bg-lightrose text-darkpink'"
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
.retro-window-light {
  box-shadow:
    inset 4px 4px 0px rgba(255, 255, 255, 0.25),
    inset -4px -4px 0px rgba(0, 0, 0, 0.35),
    8px 8px 0px #FF698C;
}

.retro-window-dark {
  box-shadow:
    inset 4px 4px 0px rgba(255, 255, 255, 0.25),
    inset -4px -4px 0px rgba(0, 0, 0, 0.35),
    8px 8px 0px #FFE4E6;
}
</style>
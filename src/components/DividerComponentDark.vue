<template>
  <div
    class="section-style-light divider-wrap"
    :style="{ '--divider-height': normalizedHeight }"
    aria-hidden="true"
  >
    <div class="section-style-dark divider-wedge wedge-dark-bottom"></div>
  </div>
</template>

<script setup>
import { computed } from 'vue';

const props = defineProps({
  height: {
    type: [Number, String],
    default: 55,
  },
});

const normalizedHeight = computed(() =>
  typeof props.height === 'number' ? `${props.height}px` : props.height
);
</script>

<style scoped>
.divider-wrap {
  position: relative;
  width: 100%;
  height: var(--divider-height, 55px);
  overflow: hidden;
  pointer-events: none;
  margin-top: -1px;
  margin-bottom: -1px;
}

.divider-wedge {
  position: absolute;
  inset: 0;
}

.wedge-dark-bottom {
  clip-path: polygon(
    -1px -1px,
    calc(100% + 1px) var(--divider-height, 55px),
    calc(100% + 1px) calc(100% + 1px),
    -1px calc(100% + 1px)
  );
}
</style>
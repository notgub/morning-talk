<script setup lang="ts">
// Shows the picture at `src`; until that file exists in public/, shows a placeholder box
// (same size) with what picture to put there and where to save it.
import { ref, watch } from 'vue'
const props = defineProps<{ src: string; w: number; h: number; label?: string }>()
const failed = ref(false)
watch(() => props.src, () => { failed.value = false })
</script>

<template>
  <img v-if="!failed" :src="src" :alt="label" :style="{ width: `${w}px`, height: `${h}px` }" @error="failed = true">
  <div v-else class="ph" :style="{ width: `${w}px`, height: `${h}px` }">
    <div class="ph-label">{{ label }}</div>
    <div class="ph-file">public{{ src }}</div>
  </div>
</template>

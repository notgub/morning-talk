<script setup lang="ts">
// Blurred full-slide background; renders nothing until the file exists.
import { ref, watch } from 'vue'
const props = defineProps<{ src: string }>()
const failed = ref(false)
watch(() => props.src, () => { failed.value = false })
</script>

<template>
  <img v-if="!failed" class="bg-blur" :src="src" alt="" @error="failed = true">
</template>

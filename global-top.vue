<script setup lang="ts">
import { computed, onBeforeUnmount, onMounted } from 'vue'
import { useNav } from '@slidev/client'

const { currentPage, total, next, prev } = useNav()
// 0% on the cover, 100% on the last slide
const pct = computed(() =>
  total.value > 1 ? ((currentPage.value - 1) / (total.value - 1)) * 100 : 100,
)

// Click on the slide → next slide; wheel scrolls slides too (keyboard arrows still work as usual).
// Global layers can mount more than once (e.g. overview thumbnails), so only one instance listens.
const FLAG = '__takClickNav'
let owner = false

function onSlide(e: MouseEvent) {
  const t = e.target as HTMLElement | null
  if (!t?.closest('#slideshow')) return // outside the slide (nav bar, panels)
  if (t.closest('a, button, input, textarea, select, [contenteditable]')) return
  if (document.querySelector('.slidev-drawing-active, svg.drauu-canvas-active')) return
  if (window.getSelection()?.toString()) return
  return true
}
function onClick(e: MouseEvent) {
  if (e.button !== 0 || !onSlide(e)) return
  next()
}

// Mouse wheel / trackpad scroll → next or previous slide (one step per gesture).
let wheelLock = 0
function onWheel(e: WheelEvent) {
  const t = e.target as HTMLElement | null
  if (!t?.closest('#slideshow')) return
  const d = Math.abs(e.deltaY) >= Math.abs(e.deltaX) ? e.deltaY : e.deltaX
  if (Math.abs(d) < 8) return
  e.preventDefault()
  const now = Date.now()
  if (now < wheelLock) { wheelLock = Math.max(wheelLock, now + 250); return } // swallow the rest of one trackpad swipe
  wheelLock = now + 700
  d > 0 ? next() : prev()
}

onMounted(() => {
  const w = window as any
  if (w[FLAG]) return
  w[FLAG] = owner = true
  window.addEventListener('click', onClick)
  window.addEventListener('wheel', onWheel, { passive: false })
})
onBeforeUnmount(() => {
  if (!owner) return
  window.removeEventListener('click', onClick)
  window.removeEventListener('wheel', onWheel)
  ;(window as any)[FLAG] = false
})
</script>

<template>
  <div class="tak-progress">
    <div class="tak-progress-bar" :style="{ width: `${pct}%` }" />
  </div>
</template>

<style>
.tak-progress {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 4px;
  background: rgba(245, 238, 225, 0.08);
  z-index: 100;
  pointer-events: none;
}
.tak-progress-bar {
  height: 100%;
  background: linear-gradient(90deg, #a9843f, #d4af6a);
  box-shadow: 0 0 12px rgba(212, 175, 106, 0.6);
  transition: width 0.6s cubic-bezier(0.2, 0.7, 0.2, 1);
}
</style>

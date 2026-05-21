<template>
  <div aria-hidden="true" style="display: none;" />
</template>

<script setup lang="ts">
import { useNav } from '@slidev/client'
import { onMounted, onUnmounted, watch } from 'vue'

type Palette = {
  start: string
  end: string
  glow: string
  text: string
  muted: string
  accent: string
}

const palettes: Palette[] = [
  {
    start: '#0f172a',
    end: '#1d4ed8',
    glow: 'rgba(96, 165, 250, 0.28)',
    text: '#eff6ff',
    muted: '#bfdbfe',
    accent: '#fbbf24',
  },
  {
    start: '#3f1d2e',
    end: '#be123c',
    glow: 'rgba(251, 113, 133, 0.28)',
    text: '#fff1f2',
    muted: '#fecdd3',
    accent: '#fde047',
  },
  {
    start: '#052e2b',
    end: '#0f766e',
    glow: 'rgba(45, 212, 191, 0.24)',
    text: '#ecfeff',
    muted: '#a5f3fc',
    accent: '#facc15',
  },
  {
    start: '#3b0764',
    end: '#7c3aed',
    glow: 'rgba(196, 181, 253, 0.24)',
    text: '#faf5ff',
    muted: '#ddd6fe',
    accent: '#fb7185',
  },
]

const { isPrintMode } = useNav()

let timer: ReturnType<typeof window.setInterval> | undefined
let paletteIndex = 0

function applyPalette(index: number) {
  if (typeof document === 'undefined')
    return

  const palette = palettes[index]
  const root = document.documentElement
  root.style.setProperty('--deck-bg-start', palette.start)
  root.style.setProperty('--deck-bg-end', palette.end)
  root.style.setProperty('--deck-glow', palette.glow)
  root.style.setProperty('--deck-text', palette.text)
  root.style.setProperty('--deck-muted', palette.muted)
  root.style.setProperty('--deck-accent', palette.accent)
}

function stopRotation() {
  if (timer) {
    window.clearInterval(timer)
    timer = undefined
  }
}

function startRotation() {
  if (typeof window === 'undefined' || timer || isPrintMode.value)
    return

  timer = window.setInterval(() => {
    paletteIndex = (paletteIndex + 1) % palettes.length
    applyPalette(paletteIndex)
  }, 5000)
}

onMounted(() => {
  applyPalette(paletteIndex)
  startRotation()
})

watch(isPrintMode, (printing) => {
  if (printing) {
    stopRotation()
    applyPalette(0)
    return
  }

  applyPalette(paletteIndex)
  startRotation()
})

onUnmounted(() => {
  stopRotation()
})
</script>

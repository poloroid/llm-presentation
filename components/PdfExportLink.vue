<template>
  <a
    class="pdf-export-link"
    :href="exportHref"
    target="_blank"
    rel="noreferrer"
  >
    Generate PDF
  </a>
</template>

<script setup lang="ts">
import { computed } from 'vue'

const exportHref = computed(() => {
  const base = typeof window === 'undefined'
    ? import.meta.env.BASE_URL
    : `${window.location.origin}${import.meta.env.BASE_URL}`

  return new URL('export', base).toString()
})
</script>

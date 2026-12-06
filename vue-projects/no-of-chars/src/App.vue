<script setup>
  import { computed, ref } from 'vue'

const text = ref('')
const segmenter = typeof Intl.Segmenter === 'function'
  ? new Intl.Segmenter(undefined, { granularity: 'grapheme' })
  : null
const characterCount = computed(() => segmenter
  ? [...segmenter.segment(text.value)].length
  : Array.from(text.value).length)
</script>

<template>
  <h2>TextArea </h2>
  <textarea v-model="text" name="textarea" id="textarea"></textarea>
  <p>Characters typed: {{ characterCount }}</p>
  <p v-if="characterCount > 50" style="color: red">Warning: More than 50 characters typed.</p>
</template>

<style scoped>
</style>
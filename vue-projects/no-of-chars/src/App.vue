<script setup>
  import { ref } from 'vue'

const text = ref('')
const isWarning = ref(false)
</script>

<template>
  <h2>TextArea </h2>
  <textarea v-model="text" name="textarea" id="textarea"></textarea>
  <p>Characters typed: {{ text.length }}</p>
  <p v-if="text.length > 50" style="color: red">Warning: More than 50 characters typed.</p>
</template>

<style scoped>
</style>
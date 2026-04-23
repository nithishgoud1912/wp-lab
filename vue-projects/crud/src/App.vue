<script setup>
import stuList from "./components/stuList.vue";
</script>

<template>
  <Suspense>
    <stuList />
    <template #fallback>
      <div>Loading...</div>
    </template>
  </Suspense>
</template>

<style scoped></style>

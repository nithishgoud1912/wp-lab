<script setup>
  import Footer from './components/Footer.vue'
  import { RouterLink, RouterView } from 'vue-router'

</script>

<template>
  <nav class="nav">
    <ul>
      <li>
        <RouterLink to="/">Home</RouterLink>
      </li>
      <li>
        <RouterLink to="/about">About</RouterLink>
      </li>
    </ul>
  </nav>
  <RouterView />
  <Footer />
</template>

<style scoped>
  * {
    margin: 0;
    padding: 0;
  }

  .nav {
    width: 100%;
    background-color: aliceblue;
    gap: 20px;
  }

  ul {
    display: flex;
    gap: 20px;
    list-style-type: none;
  }
</style>
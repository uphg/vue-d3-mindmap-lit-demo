<script setup>
import { RouterLink, RouterView } from 'vue-router'
import HelloWorld from './components/HelloWorld.vue'
</script>

<template>
  <header>
    <div class="wrapper">
      <nav>
        <RouterLink to="/">Home</RouterLink> |
        <RouterLink to="/about">About</RouterLink> |
        <RouterLink to="/mind-map">MindMap</RouterLink> |
        <RouterLink to="/mindmap-demo">Demo</RouterLink>
      </nav>
    </div>
  </header>

  <RouterView />
</template>

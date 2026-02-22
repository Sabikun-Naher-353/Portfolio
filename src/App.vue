<template>
  <Navbar />
  <router-view />
</template>

<script setup>
import Navbar from './components/Navbar.vue'
</script>

<style>
html {
  margin: 0;
  padding: 0;
  width: 100%;
  overflow-y: auto;
  overflow-x: hidden;
  scroll-behavior: smooth;
  
  background-image: url('/bg.jpg'); /* put your GIF in public/ */
  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
  background-attachment: fixed;
  box-sizing: border-box;
}

body {
  margin: 0;
  padding: 0;
  width: 100%;
  overflow: visible;
}

*, *::before, *::after {
  box-sizing: inherit;
}

#app {
  width: 100%;
}

section {
  width: 100%;
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  padding: 20px;
  text-align: center;
  scroll-margin-top: 60px;
  background: transparent;
  border-radius: 0;
}

section > * {
  margin: 0;
}

img, video {
  max-width: 100%;
  height: auto;
}
</style>
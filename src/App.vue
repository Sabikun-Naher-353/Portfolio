<template>
  <Navbar />
  <router-view />
</template>

<script setup>
import Navbar from './components/Navbar.vue'
</script>

<style>
/* 🔴 html is the ONLY scroll container */
html {
  margin: 0;
  padding: 0;
  width: 100%;
  overflow-y: auto;
  overflow-x: hidden;
  scroll-behavior: smooth;
  
  /* 🌍 GLOBAL ANIMATED GIF BACKGROUND */
  background-image: url('/bg.jpg'); /* put your GIF in public/ */
  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
  background-attachment: fixed;
  box-sizing: border-box;
}

/* 🔴 body does NOT create scrollbar */
body {
  margin: 0;
  padding: 0;
  width: 100%;
  overflow: visible;
}

/* global box sizing */
*, *::before, *::after {
  box-sizing: inherit;
}

#app {
  width: 100%;
}

/* Sections fully transparent to show GIF background */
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
  background: transparent; /* allows GIF to show through */
  border-radius: 0;
}

/* reset spacing inside sections */
section > * {
  margin: 0;
}

/* make images & videos responsive */
img, video {
  max-width: 100%;
  height: auto;
}
</style>
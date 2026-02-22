<template> 
  <section ref="sectionRef" id="home" class="home">
    <h2 class="animate hello">Hello Everyone <br></h2><br><br>
    <img src="/profile.jpg" alt="Profile" class="profile-pic animate pic" /><br>
    <h1 class="name">
      <span
        v-for="(word, wIndex) in nameWords"
        :key="wIndex"
        class="word"
      >
        <span
          v-for="(char, cIndex) in word"
          :key="cIndex"
          class="wave"
          :style="{ 'animation-delay': `${1.1 + wIndex * 0.25 + cIndex * 0.03}s` }"
        >
          {{ char }}
        </span>
      </span>
    </h1>
    <p class="animate text"><br>Welcome to my portfolio!</p>
  </section>
</template>

<script setup>
import { ref, onMounted, computed } from 'vue'

const sectionRef = ref(null)
const name = "I'm Sabikun Naher Islam Amrin"
const nameWords = computed(() =>
  name.split(' ').map(word => word.split(''))
)

onMounted(() => {
  const observer = new IntersectionObserver(
    ([entry]) => {
      const section = entry.target
      section.classList.toggle('visible', entry.isIntersecting)
    },
    { threshold: 0.3 }
  )
  if (sectionRef.value) observer.observe(sectionRef.value)
})
</script>

<style scoped>  
.home {
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
  text-align: center;
  padding: 20px;
  box-sizing: border-box;
}

.profile-pic {
  width: 250px;
  height: 250px;
  border-radius: 50%;
  object-fit: cover;
  margin-bottom: 10px;
  border: 10px solid #B99644;
  box-shadow: 0 4px 15px rgba(0,0,0,0.4);
}

.animate {
  opacity: 0;
  transform: translateY(30px);
  transition: all 0.8s ease;
}

.home.visible .animate {
  opacity: 1;
  transform: translateY(0);
}

.home.visible .hello { transition-delay: 0.1s; }
.home.visible .pic   { transition-delay: 0.6s; }
.home.visible .name  { transition-delay: 1.1s; }
.home.visible .text  { transition-delay: 2.1s; }

.name {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 0.35em;
  font-size: 2.4rem;
  color: white;
  z-index: 1;
}

.word { white-space: nowrap; }
.wave {
  display: inline-block;
  opacity: 0;
  transform: translateY(50px);
}
.home.visible .wave {
  animation: waveUp 0.4s forwards;
}

@keyframes waveUp {
  to { opacity: 1; transform: translateY(0); }
}

.hello {
  font-size: 2.8rem;
  margin-bottom: 10px;
  color: white;
  font-weight: 600;
  letter-spacing: 1px;
  z-index: 1;
}

.text {
  font-size: 1.6rem;
  color: white;
  margin-top: 10px;
  z-index: 1;
}

@media (max-width: 600px) {
  .name { font-size: 1.6rem; line-height: 1.35; padding: 0 12px; }
  .wave { transform: translateY(30px); }
  .profile-pic { width: 120px; height: 120px; }
  .hello { font-size: 1.8rem; }
  .text { font-size: 1.3rem; }
}
</style>
<template>
  <section
    class="section achievements"
    id="achievement"
    ref="achievementSection"
  >
    <h2 class="title">Achievements</h2>

    <div class="achievement-viewer">
      <button class="nav-arrow left" @click="prevAchievement">
        ‹
      </button>

      <!-- Key added to re-trigger animation -->
      <div class="achievement-box" :key="currentIndex">
        <div class="image-box">
          <img :src="currentAchievement.image" alt="achievement image" />
        </div>
        <p>{{ currentAchievement.short }}</p>
      </div>

      <button class="nav-arrow right" @click="nextAchievement">
        ›
      </button>
    </div>

    <div class="counter">
      {{ currentIndex + 1 }} / {{ achievements.length }}
    </div>
  </section>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'

import karate from '@/assets/achievements/karate.jpg'
import iupc from '@/assets/achievements/iupc.jpg'
import psc from '@/assets/achievements/psc.jpg'
import jsc from '@/assets/achievements/jsc.jpg'
import ssc from '@/assets/achievements/ssc.jpg'
import hsc from '@/assets/achievements/hsc.jpg'
import crestPSCJSC from '@/assets/achievements/cumilla-psc-jsc.jpg'
import crestHSC from '@/assets/achievements/cumilla-hsc.jpg'

const achievementSection = ref(null)
const currentIndex = ref(0)

const achievements = [
  { image: karate, short: 'Certificate for passing Karate Orange Belt Examination' },
  { image: iupc, short: 'Certificate of Participation in IMUPC' },
  { image: psc, short: 'Certificate for achieving GPA 5 in PSC' },
  { image: jsc, short: 'Certificate for achieving GPA 5 in JSC' },
  { image: ssc, short: 'Certificate for achieving GPA 4.83 in SSC' },
  { image: hsc, short: 'Certificate for achieving GPA 5 in HSC' },
  { image: crestPSCJSC, short: 'Crest from Greater Cumilla Association for GPA 5 in PSC & JSC' },
  { image: crestHSC, short: 'Crest from Greater Cumilla Association for GPA 5 in HSC' },
]

const currentAchievement = computed(() => achievements[currentIndex.value])

const nextAchievement = () => {
  currentIndex.value = (currentIndex.value + 1) % achievements.length
}

const prevAchievement = () => {
  currentIndex.value =
    (currentIndex.value - 1 + achievements.length) % achievements.length
}

onMounted(() => {
  const observer = new IntersectionObserver(
    (entries) => {
      entries.forEach(entry => {
        if (entry.isIntersecting) {
          currentIndex.value = 0
        }
      })
    },
    { threshold: 0.4 }
  )

  if (achievementSection.value) {
    observer.observe(achievementSection.value)
  }
})
</script>

<style scoped>
.section {
  min-height: 100vh;
  padding: 80px 20px;
  text-align: center;
}

.title {
  font-size: 2.4rem;
  margin-bottom: 60px;
  color: white;
}

.achievement-viewer {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 30px;
}

.achievement-box {
  background: #B99644;
  border-radius: 14px;
  padding: 24px;
  width: 320px;
  min-height: 320px;

  animation: fadeUp 0.6s ease;
}

@keyframes fadeUp {
  from {
    opacity: 0;
    transform: translateY(40px) scale(0.95);
  }
  to {
    opacity: 1;
    transform: translateY(0) scale(1);
  }
}

.image-box {
  width: 250px;
  height: 230px;
  background: rgba(255, 255, 255, 0.15);
  border-radius: 12px;

  display: flex;
  align-items: center;
  justify-content: center;

  overflow: hidden;
  margin: 0 auto 18px;
}

.image-box img {
  max-width: 100%;
  max-height: 100%;
  object-fit: contain;
}

.achievement-box p {
  color: white;
  font-weight: 600;
  font-size: 1rem;
  line-height: 1.4;
}

.nav-arrow {
  background: transparent;
  border: none;
  color: white;
  font-size: 3rem;
  cursor: pointer;
  user-select: none;
  transition: transform 0.25s ease, color 0.25s ease;
}

.nav-arrow:hover {
  transform: scale(1.25);
  color: #B99644;
}

.counter {
  margin-top: 22px;
  color: white;
  font-weight: 600;
}

@media (max-width: 500px) {
  .achievement-viewer {
    gap: 15px;
  }

  .achievement-box {
    width: 300px;
  }

  .nav-arrow {
    font-size: 2.4rem;
  }
}
</style>
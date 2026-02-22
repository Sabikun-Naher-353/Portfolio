<template>
  <section ref="sectionRef" id="resume" class="section resume">

    <h2 class="animate title">My Resume</h2>

    <p class="animate line line1">
      A concise overview of my education, skills, and technical experience.
    </p>
    <a
      href="/resume.pdf"
      download
      class="animate line line2 download-btn"
    >
      Download Resume (PDF)
    </a>

    <div class="resume-preview animate line line3">
      <iframe
        src="/resume.pdf"
        title="Resume Preview"
        frameborder="0"
      ></iframe>
    </div>

  </section>
</template>

<script setup>
import { ref, onMounted } from 'vue'

const sectionRef = ref(null)

onMounted(() => {
  const observer = new IntersectionObserver(
    ([entry]) => {
      const section = entry.target
      if (entry.isIntersecting) {
        section.classList.add('visible')
      } else {
        section.classList.remove('visible')
      }
    },
    { threshold: 0.3 }
  )

  if (sectionRef.value) observer.observe(sectionRef.value)
})
</script>

<style scoped>
.section {
  padding: 180px 20px;
  text-align: center;
  min-height: 100vh;
}

.animate {
  opacity: 0;
  transform: translateY(40px);
  transition: all 0.8s ease;
}

.resume.visible .animate {
  opacity: 1;
  transform: translateY(0);
}

.resume.visible .title { transition-delay: 0.2s; }
.resume.visible .line1 { transition-delay: 0.6s; }
.resume.visible .line2 { transition-delay: 1s; }
.resume.visible .line3 { transition-delay: 1.4s; }

h2 {
  font-size: 2.2rem;
  margin-bottom: 20px;
  color: white;
}

.line {
  font-size: 1.2rem;
  max-width: 900px;
  margin: 15px auto;
  line-height: 1.6;
  color: white;
}

.download-btn {
  display: inline-block;
  padding: 12px 26px;
  border: 2px solid white;
  border-radius: 30px;
  text-decoration: none;
  color: white;
  font-weight: 500;
  transition: all 0.3s ease;
}

.download-btn:hover {
  background: white;
  color: black;
}

.resume-preview {
  margin-top: 40px;
  width: 100%;
  max-width: 900px;
  height: 600px;
  margin-left: auto;
  margin-right: auto;
  border-radius: 12px;
  overflow: hidden;
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.4);
}

.resume-preview iframe {
  width: 100%;
  height: 100%;
}

@media (max-width: 768px) {
  .resume-preview {
    height: 450px;
  }
}

@media (max-width: 600px) {
  .section { padding: 120px 15px; }
  h2 { font-size: 1.7rem; }
  .line { font-size: 1rem; }
}
</style>
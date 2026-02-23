<template>
  <section ref="sectionRef" class="section contact" id="contact">
    <h1>Get in touch</h1><br>
    <h3>Connect with me on these platforms</h3><br>

    <div class="contact-links">
      <a :href="github" target="_blank" rel="noopener" class="link">
        <img :src="gh" alt="GitHub" />
      </a>
      <a :href="linkedin" target="_blank" rel="noopener" class="link">
        <img :src="li" alt="LinkedIn" />
      </a>
      <a :href="facebook" target="_blank" rel="noopener" class="link">
        <img :src="fb" alt="Facebook" />
      </a>
      <a :href="instagram" target="_blank" rel="noopener" class="link">
        <img :src="ig" alt="Instagram" />
      </a>
      <a :href="'https://wa.me/' + whatsapp" target="_blank" rel="noopener" class="link">
        <img :src="wa" alt="WhatsApp" />
      </a>
      <a :href="'mailto:' + email" target="_blank" rel="noopener" class="link">
        <img :src="gm" alt="Gmail" />
      </a>
      <a :href="'mailto:' + yahoo" target="_blank" rel="noopener" class="link">
        <img :src="yh" alt="Yahoo Mail" />
      </a>
      <a :href="telegram" target="_blank" rel="noopener" class="link">
        <img :src="tg" alt="Telegram" />
      </a>
    </div>
  </section>
</template>

<script setup>
import { ref, nextTick, onMounted } from 'vue'

import gm from '@/assets/logos/gm.png'
import fb from '@/assets/logos/fb.png'
import ig from '@/assets/logos/ig.png'
import li from '@/assets/logos/li.png'
import wa from '@/assets/logos/wa.png'
import yh from '@/assets/logos/yh.png'
import gh from '@/assets/logos/gh.png'
import tg from '@/assets/logos/tg.png'

const email = 's.n.i.a00134@gmail.com'
const yahoo = 'nahersabikun429@yahoo.com'
const facebook = 'https://www.facebook.com/sabikun.naher.amrin'
const instagram = 'https://www.instagram.com/naheramrin112'
const linkedin = 'https://www.linkedin.com/in/sabikun-naher-islam-amrin-2351882a9'
const whatsapp = '8801999704599'
const github = 'https://github.com/Sabikun-Naher-353'
const telegram = 'https://t.me/sabikun353'

const sectionRef = ref(null)

const animateLinks = () => {
  if (!sectionRef.value) return
  const links = sectionRef.value.querySelectorAll('.link')

  links.forEach(link => link.classList.remove('animate-link'))

  nextTick(() => {
    links.forEach((link, index) => {
      link.style.animationDelay = `${index * 0.2}s`
      link.classList.add('animate-link')
    })
  })
}

onMounted(() => {
  const observer = new IntersectionObserver(
    ([entry]) => {
      if (entry.isIntersecting) {
        entry.target.classList.add('visible')
        animateLinks()
      } else {
        entry.target.classList.remove('visible')
      }
    },
    { threshold: 0.2 }
  )

  if (sectionRef.value) observer.observe(sectionRef.value)
})
</script>

<style scoped>
.section {
  min-height: 80vh;
  display: flex;
  flex-direction: column;
  opacity: 0;
  transform: translateY(50px);
  transition: all 0.5s ease;
  padding: 0px 80px 100px 80px;
  text-align: center;
}

.section.visible {
  opacity: 1;
  transform: translateY(0);
}

.contact {
  color: white;
}

.contact-links {
  display: flex;
  gap: 20px;
  flex-wrap: wrap;
  margin-top: 20px;
  justify-content: center;
}

.contact-links a {
  opacity: 0;
  transform: translateY(30px);
}

.contact-links a.animate-link {
  animation: fadeInUp 0.5s forwards;
}

@keyframes fadeInUp {
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.contact-links a img {
  width: 50px;
  height: 50px;
  object-fit: contain;
  transition: transform 0.3s;
}

.contact-links a:hover img {
  transform: scale(1.2);
}

@media (max-width: 600px) {
  .contact-links {
    flex-direction: column;
    gap: 15px;
  }
}
</style>
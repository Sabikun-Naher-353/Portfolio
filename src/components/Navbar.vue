<template>
  <nav class="navbar">
    <div class="menu-btn" @click="toggleMenu">☰</div>
    <ul :class="{ show: isOpen }">
      <li :class="{ active: activeSection === 'home' }" @click="goToSection('home')">Home</li>
      <li :class="{ active: activeSection === 'about' }" @click="goToSection('about')">About</li>
      <li :class="{ active: activeSection === 'education' }" @click="goToSection('education')">Education</li>
      <li :class="{ active: activeSection === 'skills' }" @click="goToSection('skills')">Skills</li>
      <li :class="{ active: activeSection === 'achievement' }" @click="goToSection('achievement')">Achievement</li>
      <li :class="{ active: activeSection === 'projects' }" @click="goToSection('projects')">Projects</li>
      <li :class="{ active: activeSection === 'resume' }" @click="goToSection('resume')">Resume</li>
      <li :class="{ active: activeSection === 'contact' }" @click="goToSection('contact')">Contact</li>
    </ul>
  </nav>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount, watch } from 'vue'
import { useRouter, useRoute } from 'vue-router'

const isOpen = ref(false)
const router = useRouter()
const route = useRoute()

const toggleMenu = () => {
  isOpen.value = !isOpen.value
}

const goToSection = async (sectionId) => {
  isOpen.value = false
  if (route.path !== '/') {
    await router.push('/')
  }
  setTimeout(() => {
    const navbarHeight = 60
    const el = document.getElementById(sectionId)
    if (el) {
      const top = el.offsetTop - navbarHeight
      window.scrollTo({ top, behavior: 'smooth' })
    }
  }, 50)
}

const activeSection = ref('home')
const sections = ['home','about','education','skills','achievement','projects','resume','contact']

const updateActiveSection = () => {
  if (route.path !== '/') return   // 🔥 prevent auto-home when not on main page

  const scrollPos = window.scrollY + 80 
  const windowBottom = scrollPos + window.innerHeight

  for (let i = sections.length - 1; i >= 0; i--) {
    const el = document.getElementById(sections[i])
    if (el) {
      const top = el.offsetTop
      const bottom = top + el.offsetHeight
      if ((scrollPos >= top && scrollPos < bottom) || (windowBottom >= bottom && i === sections.length - 1)) {
        activeSection.value = sections[i]
        return
      }
    }
  }

  activeSection.value = 'home'
}

onMounted(() => {
  window.addEventListener('scroll', updateActiveSection)
  updateActiveSection() 
})

onBeforeUnmount(() => {
  window.removeEventListener('scroll', updateActiveSection)
})

/* ✅ ADDED THIS PART ONLY */
watch(() => route.path, (newPath) => {
  if (newPath === '/') {
    updateActiveSection()
  } else {
    // When you go to other pages from Skills
    activeSection.value = 'skills'
  }
})
</script>

<style scoped>
.navbar {
  position: fixed;
  top: 20px;
  right: 20px;
  z-index: 1000;
}

.menu-btn {
  font-size: 26px;
  padding: 8px 14px;
  border-radius: 6px;
  cursor: pointer;
  user-select: none;
  z-index: 1100;
  color: white;
}

ul {
  list-style: none;
  margin: 0;
  padding: 10px;
  border-radius: 8px;
  display: none;
  flex-direction: column;
  gap: 10px;
  position: absolute;
  right: 0;
  top: 45px;
  box-shadow: 0 4px 10px rgba(0,0,0,0.1);
}

ul.show {
  display: flex;
}

li {
  cursor: pointer;
  color: white;
  font-weight: bold;
  transition: color 0.3s, transform 0.2s;
}

li:hover {
  color: #CDB474;
  transform: translateX(5px);
}

li.active {
  color: #CDB474;
}

@media (max-width: 767px) {
  ul {
    position: fixed;
    top: 50px;               
    right: 10px;             
    width: 180px;         
    height: auto;         
    background-color: rgba(12, 42, 86, 0.95);
    flex-direction: column;
    padding: 20px;
    gap: 15px;
    border-radius: 10px;
    z-index: 1050;
    transform: translateY(-20px);
    opacity: 0;
    transition: transform 0.3s ease, opacity 0.3s ease;
  }

  ul.show {
    transform: translateY(0); 
    opacity: 1;
  }

  .menu-btn {
    display: block;
  }
}

@media (min-width: 768px) {
  .menu-btn { display: none; }

  ul {
    display: flex !important;
    flex-direction: row;
    gap: 15px;
    margin: 0;
    position: static;
    background-color: transparent;
    border-radius: 0;
    box-shadow: none;
  }

  li { color: white; transform: none; }

  li:hover { color: #CDB474; transform: none; }
}
</style>
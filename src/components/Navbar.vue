<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const isMenuOpen = ref(false)
const isScrolled = ref(false)
const activeLink = ref('inicio')

const navLinks = [
  { id: 'inicio', label: 'Inicio', href: '#hero' },
  { id: 'cursos', label: 'Cursos', href: '#courses' },
  { id: 'tecnologias', label: 'Tecnologías', href: '#technologies' },
  { id: 'proyectos', label: 'Proyectos', href: '#projects' },
  { id: 'contacto', label: 'Contacto', href: '#contact' },
]

const toggleMenu = () => {
  isMenuOpen.value = !isMenuOpen.value
}

const closeMenu = () => {
  isMenuOpen.value = false
}

const handleScroll = () => {
  isScrolled.value = window.scrollY > 50

  const sections = navLinks.map(link => {
    const el = document.querySelector(link.href)
    if (!el) return { id: link.id, top: 0, bottom: 0 }
    const rect = el.getBoundingClientRect()
    return { id: link.id, top: rect.top, bottom: rect.bottom }
  })

  const current = sections.find(section => {
    return section.top <= 100 && section.bottom > 100
  })

  if (current) {
    activeLink.value = current.id
  }
}

onMounted(() => {
  window.addEventListener('scroll', handleScroll)
})

onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll)
})
</script>

<template>
  <nav :class="['navbar', { 'navbar--scrolled': isScrolled }]">
    <div class="navbar__container container">
      <a href="#hero" class="navbar__logo" @click="closeMenu">
        <span class="navbar__logo-icon">&lt;/&gt;</span>
        <span class="navbar__logo-text">DevCode</span>
      </a>

      <button
        :class="['navbar__toggle', { 'navbar__toggle--active': isMenuOpen }]"
        @click="toggleMenu"
        aria-label="Menú de navegación"
      >
        <span></span>
        <span></span>
        <span></span>
      </button>

      <div :class="['navbar__menu', { 'navbar__menu--open': isMenuOpen }]">
        <ul class="navbar__links">
          <li v-for="link in navLinks" :key="link.id">
            <a
              :href="link.href"
              :class="['navbar__link', { 'navbar__link--active': activeLink === link.id }]"
              @click="closeMenu"
            >
              {{ link.label }}
            </a>
          </li>
        </ul>

        <a href="#contact" class="btn btn-primary navbar__cta" @click="closeMenu">
          Comenzar
        </a>
      </div>
    </div>
  </nav>
</template>

<style scoped>
.navbar {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  z-index: 1000;
  height: var(--navbar-height);
  background: transparent;
  transition: all var(--transition-base);
}

.navbar--scrolled {
  background: rgba(10, 10, 15, 0.95);
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
  border-bottom: 1px solid var(--border-color);
}

.navbar__container {
  display: flex;
  align-items: center;
  justify-content: space-between;
  height: 100%;
}

.navbar__logo {
  display: flex;
  align-items: center;
  gap: var(--space-2);
  font-size: var(--text-xl);
  font-weight: var(--font-bold);
}

.navbar__logo-icon {
  font-family: var(--font-mono);
  background: var(--gradient-primary);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  font-size: var(--text-2xl);
}

.navbar__logo-text {
  background: var(--gradient-primary);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.navbar__toggle {
  display: none;
  flex-direction: column;
  gap: 5px;
  padding: var(--space-2);
  z-index: 1001;
}

.navbar__toggle span {
  display: block;
  width: 24px;
  height: 2px;
  background: var(--text-primary);
  border-radius: 2px;
  transition: all var(--transition-base);
}

.navbar__toggle--active span:nth-child(1) {
  transform: rotate(45deg) translate(5px, 5px);
}

.navbar__toggle--active span:nth-child(2) {
  opacity: 0;
}

.navbar__toggle--active span:nth-child(3) {
  transform: rotate(-45deg) translate(5px, -5px);
}

.navbar__menu {
  display: flex;
  align-items: center;
  gap: var(--space-8);
}

.navbar__links {
  display: flex;
  align-items: center;
  gap: var(--space-6);
}

.navbar__link {
  font-size: var(--text-sm);
  font-weight: var(--font-medium);
  color: var(--text-secondary);
  transition: color var(--transition-base);
  position: relative;
  padding: var(--space-1) 0;
}

.navbar__link::after {
  content: '';
  position: absolute;
  bottom: -2px;
  left: 0;
  width: 0;
  height: 2px;
  background: var(--gradient-primary);
  transition: width var(--transition-base);
  border-radius: 2px;
}

.navbar__link:hover {
  color: var(--text-primary);
}

.navbar__link:hover::after {
  width: 100%;
}

.navbar__link--active {
  color: var(--text-primary);
}

.navbar__link--active::after {
  width: 100%;
}

.navbar__cta {
  padding: var(--space-2) var(--space-5);
  font-size: var(--text-sm);
}

/* Mobile styles */
@media (max-width: 768px) {
  .navbar__toggle {
    display: flex;
  }

  .navbar__menu {
    position: fixed;
    top: 0;
    right: -100%;
    width: 280px;
    height: 100vh;
    background: var(--bg-secondary);
    flex-direction: column;
    justify-content: center;
    gap: var(--space-8);
    padding: var(--space-8);
    border-left: 1px solid var(--border-color);
    transition: right var(--transition-base);
  }

  .navbar__menu--open {
    right: 0;
  }

  .navbar__links {
    flex-direction: column;
    gap: var(--space-4);
  }

  .navbar__link {
    font-size: var(--text-lg);
  }
}
</style>

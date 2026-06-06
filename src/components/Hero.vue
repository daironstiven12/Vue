<script setup>
import heroImage from '@/assets/hero.png'
</script>

<template>
  <section id="hero" class="hero">
    <div class="hero__bg">
      <div class="hero__gradient hero__gradient--1"></div>
      <div class="hero__gradient hero__gradient--2"></div>
    </div>

    <div class="hero__container container">
      <div class="hero__content">
        <span class="hero__badge">🚀 Nueva cohorte abierta</span>

        <h1 class="hero__title">
          Aprende Programación
          <span class="hero__title--gradient">Desde Cero</span>
          y Construye Proyectos Reales
        </h1>

        <p class="hero__subtitle">
          Domina las tecnologías más demandadas: HTML, CSS, JavaScript, Vue, React, Angular,
          Node.js y Python. Clases en vivo con mentores expertos.
        </p>

        <div class="hero__actions">
          <a href="#contact" class="btn btn-primary hero__btn">
            Comenzar Ahora
            <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
              <line x1="5" y1="12" x2="19" y2="12"></line>
              <polyline points="12 5 19 12 12 19"></polyline>
            </svg>
          </a>
          <a href="#courses" class="btn btn-secondary hero__btn">
            Ver Cursos
          </a>
        </div>

        <div class="hero__stats">
          <div class="hero__stat">
            <span class="hero__stat-number">500+</span>
            <span class="hero__stat-label">Estudiantes</span>
          </div>
          <div class="hero__stat">
            <span class="hero__stat-number">12+</span>
            <span class="hero__stat-label">Cursos</span>
          </div>
          <div class="hero__stat">
            <span class="hero__stat-number">98%</span>
            <span class="hero__stat-label">Satisfacción</span>
          </div>
        </div>
      </div>

      <div class="hero__image-wrapper">
        <div class="hero__image-glow"></div>
        <img :src="heroImage" alt="Estudiante programando" class="hero__image" />
      </div>
    </div>
  </section>
</template>

<style scoped>
.hero {
  position: relative;
  min-height: 100vh;
  display: flex;
  align-items: center;
  padding-top: var(--navbar-height);
  overflow: hidden;
}

.hero__bg {
  position: absolute;
  inset: 0;
  overflow: hidden;
}

.hero__gradient {
  position: absolute;
  border-radius: 50%;
  filter: blur(100px);
  opacity: 0.15;
}

.hero__gradient--1 {
  width: 600px;
  height: 600px;
  background: var(--color-primary);
  top: -200px;
  right: -200px;
  animation: float 8s ease-in-out infinite;
}

.hero__gradient--2 {
  width: 400px;
  height: 400px;
  background: var(--color-secondary);
  bottom: -100px;
  left: -100px;
  animation: float 10s ease-in-out infinite reverse;
}

.hero__container {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: var(--space-16);
  align-items: center;
  position: relative;
  z-index: 1;
}

.hero__badge {
  display: inline-flex;
  align-items: center;
  gap: var(--space-2);
  padding: var(--space-2) var(--space-4);
  background: var(--color-primary-light);
  border: 1px solid var(--border-color);
  border-radius: 100px;
  font-size: var(--text-sm);
  color: var(--color-primary);
  margin-bottom: var(--space-6);
  animation: fadeInUp 0.6s ease both;
}

.hero__title {
  font-size: var(--text-5xl);
  font-weight: var(--font-bold);
  line-height: var(--line-height-tight);
  margin-bottom: var(--space-6);
  animation: fadeInUp 0.6s ease 0.1s both;
}

.hero__title--gradient {
  background: var(--gradient-primary);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  display: block;
}

.hero__subtitle {
  font-size: var(--text-lg);
  color: var(--text-secondary);
  line-height: var(--line-height-relaxed);
  margin-bottom: var(--space-8);
  max-width: 540px;
  animation: fadeInUp 0.6s ease 0.2s both;
}

.hero__actions {
  display: flex;
  gap: var(--space-4);
  margin-bottom: var(--space-12);
  animation: fadeInUp 0.6s ease 0.3s both;
}

.hero__btn {
  padding: var(--space-4) var(--space-8);
  font-size: var(--text-base);
}

.hero__stats {
  display: flex;
  gap: var(--space-8);
  animation: fadeInUp 0.6s ease 0.4s both;
}

.hero__stat {
  display: flex;
  flex-direction: column;
  gap: var(--space-1);
}

.hero__stat-number {
  font-size: var(--text-2xl);
  font-weight: var(--font-bold);
  background: var(--gradient-primary);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.hero__stat-label {
  font-size: var(--text-sm);
  color: var(--text-muted);
}

.hero__image-wrapper {
  position: relative;
  display: flex;
  justify-content: center;
  align-items: center;
  animation: fadeIn 0.8s ease 0.4s both;
}

.hero__image-glow {
  position: absolute;
  width: 80%;
  height: 80%;
  background: var(--gradient-primary);
  border-radius: 50%;
  filter: blur(80px);
  opacity: 0.3;
  animation: float 6s ease-in-out infinite;
}

.hero__image {
  width: 100%;
  max-width: 500px;
  border-radius: var(--border-radius-lg);
  position: relative;
  z-index: 1;
  box-shadow: var(--shadow-lg);
}

@media (max-width: 968px) {
  .hero__container {
    grid-template-columns: 1fr;
    text-align: center;
    gap: var(--space-8);
  }

  .hero__subtitle {
    margin: 0 auto var(--space-8);
  }

  .hero__actions {
    justify-content: center;
  }

  .hero__stats {
    justify-content: center;
  }

  .hero__image-wrapper {
    display: none;
  }
}

@media (max-width: 480px) {
  .hero__actions {
    flex-direction: column;
    align-items: center;
  }

  .hero__stats {
    flex-wrap: wrap;
    gap: var(--space-6);
  }
}
</style>

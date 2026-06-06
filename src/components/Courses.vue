<script setup>
const courses = [
  {
    title: 'Desarrollo Web Completo',
    description: 'Aprende HTML, CSS y JavaScript desde cero. Construye tu primer sitio web profesional.',
    duration: '12 semanas',
    level: 'Principiante',
    image: '🌐',
    color: '#6c5ce7'
  },
  {
    title: 'JavaScript Profesional',
    description: 'Domina el lenguaje más usado de la web. ES6+, async/await, closures y más.',
    duration: '10 semanas',
    level: 'Intermedio',
    image: '⚡',
    color: '#f7df1e'
  },
  {
    title: 'Vue.js de Principiante a Experto',
    description: 'Composición API, Vue Router, Pinia, y proyectos reales con el framework progresivo.',
    duration: '8 semanas',
    level: 'Principiante',
    image: '💚',
    color: '#4fc08d'
  },
  {
    title: 'Angular Avanzado',
    description: 'RxJS, NgRx, módulos lazy, y arquitectura enterprise con TypeScript.',
    duration: '10 semanas',
    level: 'Avanzado',
    image: '🔷',
    color: '#dd0031'
  },
  {
    title: 'Backend con Node.js',
    description: 'Crea APIs REST, autenticación, bases de datos y despliegue en producción.',
    duration: '10 semanas',
    level: 'Intermedio',
    image: '🟢',
    color: '#339933'
  },
  {
    title: 'Python desde Cero',
    description: 'Fundamentos, POO, APIs con FastAPI, análisis de datos y automatización.',
    duration: '8 semanas',
    level: 'Principiante',
    image: '🐍',
    color: '#3776ab'
  }
]
</script>

<template>
  <section id="courses" class="courses">
    <div class="container">
      <div class="section-header">
        <h2>Nuestros Cursos</h2>
        <p>Programas diseñados para llevarte de principiante a profesional con proyectos prácticos.</p>
      </div>

      <div class="courses__grid">
        <article
          v-for="course in courses"
          :key="course.title"
          class="course-card"
        >
          <div class="course-card__image" :style="{ background: `${course.color}20` }">
            <span class="course-card__emoji">{{ course.image }}</span>
          </div>

          <div class="course-card__body">
            <div class="course-card__meta">
              <span class="course-card__duration">
                <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                  <circle cx="12" cy="12" r="10"></circle>
                  <polyline points="12 6 12 12 16 14"></polyline>
                </svg>
                {{ course.duration }}
              </span>
              <span class="course-card__level">{{ course.level }}</span>
            </div>

            <h3 class="course-card__title">{{ course.title }}</h3>
            <p class="course-card__description">{{ course.description }}</p>

            <a href="#contact" class="course-card__link">
              Más información
              <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                <line x1="5" y1="12" x2="19" y2="12"></line>
                <polyline points="12 5 19 12 12 19"></polyline>
              </svg>
            </a>
          </div>
        </article>
      </div>
    </div>
  </section>
</template>

<style scoped>
.courses__grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: var(--space-6);
}

.course-card {
  background: var(--bg-card);
  border: 1px solid var(--border-color);
  border-radius: var(--border-radius-lg);
  overflow: hidden;
  transition: all var(--transition-base);
}

.course-card:hover {
  transform: translateY(-4px);
  border-color: var(--color-primary);
  box-shadow: var(--shadow-glow);
}

.course-card__image {
  height: 160px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 3rem;
}

.course-card__emoji {
  transition: transform var(--transition-base);
}

.course-card:hover .course-card__emoji {
  transform: scale(1.2) rotate(-10deg);
}

.course-card__body {
  padding: var(--space-6);
}

.course-card__meta {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: var(--space-4);
}

.course-card__duration {
  display: flex;
  align-items: center;
  gap: var(--space-1);
  font-size: var(--text-xs);
  color: var(--text-muted);
}

.course-card__level {
  font-size: var(--text-xs);
  padding: var(--space-1) var(--space-3);
  background: var(--color-primary-light);
  color: var(--color-primary);
  border-radius: 100px;
  font-weight: var(--font-medium);
}

.course-card__title {
  font-size: var(--text-lg);
  font-weight: var(--font-semibold);
  margin-bottom: var(--space-2);
}

.course-card__description {
  font-size: var(--text-sm);
  color: var(--text-secondary);
  line-height: var(--line-height-relaxed);
  margin-bottom: var(--space-4);
}

.course-card__link {
  display: inline-flex;
  align-items: center;
  gap: var(--space-1);
  font-size: var(--text-sm);
  color: var(--color-primary);
  font-weight: var(--font-medium);
  transition: gap var(--transition-base);
}

.course-card__link:hover {
  gap: var(--space-2);
}

@media (max-width: 968px) {
  .courses__grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 600px) {
  .courses__grid {
    grid-template-columns: 1fr;
  }
}
</style>

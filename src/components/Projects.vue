<script setup>
const projects = [
  {
    title: 'Tienda Online',
    description: 'E-commerce completo con carrito de compras, pasarela de pago y panel de administración.',
    tech: ['Vue.js', 'Node.js', 'MongoDB'],
    color: '#6c5ce7'
  },
  {
    title: 'Dashboard Analytics',
    description: 'Panel de control con gráficos interactivos, filtros en tiempo real y exportación de datos.',
    tech: ['React', 'Python', 'PostgreSQL'],
    color: '#00cec9'
  },
  {
    title: 'Blog Platform',
    description: 'CMS moderno con editor Markdown, comentarios y sistema de roles.',
    tech: ['Angular', 'Node.js', 'MySQL'],
    color: '#f7df1e'
  },
  {
    title: 'Sistema de Ventas',
    description: 'CRM con facturación, inventario, reportes y notificaciones en tiempo real.',
    tech: ['Vue.js', 'Python', 'PostgreSQL'],
    color: '#ff6b6b'
  },
  {
    title: 'Portafolio Profesional',
    description: 'Portafolio personal con modo oscuro, animaciones y diseño responsive.',
    tech: ['React', 'CSS', 'Framer Motion'],
    color: '#4fc08d'
  }
]
</script>

<template>
  <section id="projects" class="projects">
    <div class="container">
      <div class="section-header">
        <h2>Proyectos Reales</h2>
        <p>Estos son algunos proyectos que construirás durante tu formación.</p>
      </div>

      <div class="projects__grid">
        <article
          v-for="project in projects"
          :key="project.title"
          class="project-card"
        >
          <div class="project-card__header" :style="{ background: `${project.color}15` }">
            <div class="project-card__icon" :style="{ background: project.color }">
              <svg viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2">
                <polyline points="16 18 22 12 16 6"></polyline>
                <polyline points="8 6 2 12 8 18"></polyline>
              </svg>
            </div>
          </div>

          <div class="project-card__body">
            <h3 class="project-card__title">{{ project.title }}</h3>
            <p class="project-card__description">{{ project.description }}</p>
            <div class="project-card__techs">
              <span
                v-for="tech in project.tech"
                :key="tech"
                class="project-card__tech"
              >{{ tech }}</span>
            </div>
          </div>
        </article>
      </div>
    </div>
  </section>
</template>

<style scoped>
.projects {
  background: var(--bg-secondary);
}

.projects__grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: var(--space-6);
}

.project-card {
  background: var(--bg-card);
  border: 1px solid var(--border-color);
  border-radius: var(--border-radius-lg);
  overflow: hidden;
  transition: all var(--transition-base);
}

.project-card:hover {
  transform: translateY(-4px);
  border-color: var(--color-primary);
  box-shadow: var(--shadow-glow);
}

.project-card__header {
  height: 140px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.project-card__icon {
  width: 56px;
  height: 56px;
  border-radius: var(--border-radius-md);
  display: flex;
  align-items: center;
  justify-content: center;
  padding: var(--space-3);
  opacity: 0.9;
  transition: transform var(--transition-base);
}

.project-card:hover .project-card__icon {
  transform: scale(1.1) rotate(-5deg);
}

.project-card__body {
  padding: var(--space-6);
}

.project-card__title {
  font-size: var(--text-lg);
  font-weight: var(--font-semibold);
  margin-bottom: var(--space-2);
}

.project-card__description {
  font-size: var(--text-sm);
  color: var(--text-secondary);
  line-height: var(--line-height-relaxed);
  margin-bottom: var(--space-4);
}

.project-card__techs {
  display: flex;
  flex-wrap: wrap;
  gap: var(--space-2);
}

.project-card__tech {
  font-size: var(--text-xs);
  padding: var(--space-1) var(--space-3);
  background: var(--color-primary-light);
  color: var(--color-primary);
  border-radius: 100px;
  font-weight: var(--font-medium);
}

@media (max-width: 968px) {
  .projects__grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 600px) {
  .projects__grid {
    grid-template-columns: 1fr;
  }
}
</style>

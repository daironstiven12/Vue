<script setup>
const testimonials = [
  {
    name: 'Ana García',
    role: 'Desarrolladora Frontend',
    avatar: 'AG',
    comment: 'DevCode transformó mi vida. Empecé sin saber nada de programación y en 6 meses conseguí mi primer trabajo como desarrolladora. Los mentores son increíbles.',
    rating: 5
  },
  {
    name: 'Carlos Mendoza',
    role: 'Ingeniero de Software',
    avatar: 'CM',
    comment: 'La mejor inversión de mi carrera. Los proyectos reales y las mentorías personalizadas marcaron la diferencia. Ahora trabajo en una startup tech.',
    rating: 5
  },
  {
    name: 'María Torres',
    role: 'Full Stack Developer',
    avatar: 'MT',
    comment: 'La comunidad es espectacular. Siempre hay alguien dispuesto a ayudar. Los cursos están muy bien estructurados y el material es de primera calidad.',
    rating: 5
  },
  {
    name: 'Diego Ramírez',
    role: 'Analista de Datos',
    avatar: 'DR',
    comment: 'Tomé el curso de Python y quedé impresionado con la calidad. Las clases en vivo y el soporte técnico hicieron que aprender fuera muy fácil.',
    rating: 4
  },
  {
    name: 'Valentina Silva',
    role: 'Tech Lead',
    avatar: 'VS',
    comment: 'Buscaba actualizar mis conocimientos y DevCode superó mis expectativas. Los cursos avanzados de Vue y React son simplemente los mejores.',
    rating: 5
  },
  {
    name: 'Roberto Castillo',
    role: 'Desarrollador Backend',
    avatar: 'RC',
    comment: 'El curso de Node.js me dio las bases para construir APIs robustas. Ahora lidero el backend de mi empresa. 100% recomendado.',
    rating: 5
  }
]

const renderStars = (rating) => {
  return '★'.repeat(rating) + '☆'.repeat(5 - rating)
}
</script>

<template>
  <section id="testimonials" class="testimonials">
    <div class="container">
      <div class="section-header">
        <h2>Lo que dicen nuestros estudiantes</h2>
        <p>Más de 500 estudiantes han transformado su carrera con nosotros.</p>
      </div>

      <div class="testimonials__grid">
        <article
          v-for="testimonial in testimonials"
          :key="testimonial.name"
          class="testimonial-card"
        >
          <div class="testimonial-card__stars">
            {{ renderStars(testimonial.rating) }}
          </div>

          <p class="testimonial-card__comment">"{{ testimonial.comment }}"</p>

          <div class="testimonial-card__author">
            <div class="testimonial-card__avatar">
              {{ testimonial.avatar }}
            </div>
            <div class="testimonial-card__info">
              <strong class="testimonial-card__name">{{ testimonial.name }}</strong>
              <span class="testimonial-card__role">{{ testimonial.role }}</span>
            </div>
          </div>
        </article>
      </div>
    </div>
  </section>
</template>

<style scoped>
.testimonials {
  background: var(--bg-secondary);
}

.testimonials__grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: var(--space-6);
}

.testimonial-card {
  background: var(--bg-card);
  border: 1px solid var(--border-color);
  border-radius: var(--border-radius-lg);
  padding: var(--space-8);
  display: flex;
  flex-direction: column;
  gap: var(--space-4);
  transition: all var(--transition-base);
}

.testimonial-card:hover {
  border-color: var(--color-primary);
  transform: translateY(-4px);
  box-shadow: var(--shadow-glow);
}

.testimonial-card__stars {
  color: #f7c948;
  font-size: var(--text-lg);
  letter-spacing: 2px;
}

.testimonial-card__comment {
  font-size: var(--text-sm);
  color: var(--text-secondary);
  line-height: var(--line-height-relaxed);
  flex: 1;
}

.testimonial-card__author {
  display: flex;
  align-items: center;
  gap: var(--space-3);
  padding-top: var(--space-4);
  border-top: 1px solid var(--border-color);
}

.testimonial-card__avatar {
  width: 44px;
  height: 44px;
  border-radius: 50%;
  background: var(--gradient-primary);
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: var(--text-sm);
  font-weight: var(--font-bold);
  color: white;
  flex-shrink: 0;
}

.testimonial-card__info {
  display: flex;
  flex-direction: column;
}

.testimonial-card__name {
  font-size: var(--text-sm);
  font-weight: var(--font-semibold);
}

.testimonial-card__role {
  font-size: var(--text-xs);
  color: var(--text-muted);
}

@media (max-width: 968px) {
  .testimonials__grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 600px) {
  .testimonials__grid {
    grid-template-columns: 1fr;
  }
}
</style>

<script setup>
const technologies = [
  {
    name: 'HTML',
    description: 'Estructura semántica y accesible para la web moderna.',
    color: '#e34f26',
    gradient: 'linear-gradient(135deg, #e34f26, #f06529)',
    icon: '<svg viewBox="0 0 24 24" fill="currentColor"><path d="M1.5 0h21l-1.91 21.563L11.99 24l-8.57-2.438L1.5 0zm7.98 4.29l.01 3.72H5.99l-.19 2.07h3.72v3.72H5.96l.56 6.08 5.48 1.52 5.45-1.52.38-4.2h-2.74l-.2 2.13-2.89.78-2.91-.78-.19-2.02h2.91v-2.03H8.23l-.63-6.87h8.79l.19 2.12h2.75l-.37-4.29-6.12-1.56-6.12 1.56z"/></svg>'
  },
  {
    name: 'CSS',
    description: 'Diseños responsive, animaciones y layouts modernos.',
    color: '#1572b6',
    gradient: 'linear-gradient(135deg, #1572b6, #33a9dc)',
    icon: '<svg viewBox="0 0 24 24" fill="currentColor"><path d="M1.5 0h21l-1.91 21.563L11.99 24l-8.57-2.438L1.5 0zm17.09 4.413L5.41 4.41l.213 2.622 10.125.002-.255 2.716H7.664l.245 3.283h7.983l-.456 4.956-4.218 1.169-4.236-1.158-.287-3.217H6.313l.52 5.793 5.182 1.873 5.168-1.856.802-8.963H9.936l-.151-2.142h9.799l.105-1.188z"/></svg>'
  },
  {
    name: 'JavaScript',
    description: 'Lógica, interactividad y el lenguaje de la web.',
    color: '#f7df1e',
    gradient: 'linear-gradient(135deg, #f7df1e, #f0db4f)',
    icon: '<svg viewBox="0 0 24 24" fill="currentColor"><path d="M0 0h24v24H0V0zm22.034 18.276c-.175-1.095-.888-2.015-3.003-2.873-.736-.345-1.554-.585-1.797-1.14-.091-.33-.105-.51-.046-.705.15-.646.915-.84 1.515-.66.39.12.75.42.976.9 1.034-.676 1.034-.676 1.755-1.125-.27-.42-.404-.601-.586-.78-.63-.705-1.469-1.065-2.834-1.034l-.705.089c-.676.165-1.32.525-1.71 1.005-1.14 1.291-.811 3.541.569 4.471 1.365 1.02 3.361 1.244 3.616 2.205.24 1.17-.87 1.545-1.966 1.41-.811-.18-1.26-.586-1.755-1.336l-1.83 1.051c.21.48.45.689.81 1.109 1.74 1.756 6.09 1.666 6.871-1.004.029-.09.24-.705.074-1.65l.046.067zm-8.983-7.245h-2.248c0 1.938-.009 3.864-.009 5.805 0 1.232.063 2.363.138 2.711.086.419.324.84.631 1.091.495.405 1.184.51 1.799.375.495-.105.976-.405 1.215-.825l.15-.105.825 1.485.03-.015c-.495.57-1.125.885-2.04.885-1.14 0-2.325-.585-2.745-1.485-.27-.585-.389-1.17-.389-2.73 0-2.606.015-5.201.015-7.799h2.749v.003z"/></svg>'
  },
  {
    name: 'Vue.js',
    description: 'Framework progresivo para interfaces modernas.',
    color: '#4fc08d',
    gradient: 'linear-gradient(135deg, #4fc08d, #3b9e6f)',
    icon: '<svg viewBox="0 0 24 24" fill="currentColor"><path d="M24 1.61H14.06L12 5.16 9.94 1.61H0l12 20.78ZM12 14.08 5.16 2.23h4.43L12 6.41l2.41-4.18h4.43Z"/></svg>'
  },
  {
    name: 'Angular',
    description: 'Framework robusto para aplicaciones empresariales.',
    color: '#dd0031',
    gradient: 'linear-gradient(135deg, #dd0031, #c3002f)',
    icon: '<svg viewBox="0 0 24 24" fill="currentColor"><path d="M9.93 12.645h4.134L11.996 7.74M11.996.009L.686 3.988l1.725 14.76 9.585 5.243 9.585-5.242L23.308 3.99 11.996.01zm7.058 18.297h-2.636l-1.42-3.501H8.995l-1.42 3.501H4.937l7.06-13.31 7.057 13.31z"/></svg>'
  },
  {
    name: 'React',
    description: 'Biblioteca para interfaces dinámicas y rápidas.',
    color: '#61dafb',
    gradient: 'linear-gradient(135deg, #61dafb, #4fa8c7)',
    icon: '<svg viewBox="0 0 24 24" fill="currentColor"><path d="M12 10.11c1.045 0 1.89.846 1.89 1.89 0 1.045-.845 1.89-1.89 1.89s-1.89-.845-1.89-1.89c0-1.044.845-1.89 1.89-1.89zm0 6.592c4.134 0 7.484-.67 7.484-1.498 0-.826-3.35-1.498-7.484-1.498s-7.484.672-7.484 1.498c0 .828 3.35 1.498 7.484 1.498zm0-10.405c4.134 0 7.484.671 7.484 1.498 0 .404-1.62.957-4.144 1.236-.382.042-.777.078-1.184.108-.193.015-.388.028-.584.04h-.036c-.243.013-.494.022-.75.028h-.007c-.256-.006-.507-.015-.75-.028h-.036c-.196-.012-.391-.025-.584-.04-.407-.03-.802-.066-1.184-.108-2.524-.279-4.144-.832-4.144-1.236 0-.827 3.35-1.498 7.484-1.498zm0 12.234c-2.05 0-3.99-.192-5.563-.523-1.888-.397-3.04-.963-3.04-1.589v2.186c0 .826 3.35 1.498 7.484 1.498s7.484-.672 7.484-1.498v-2.186c0 .626-1.152 1.192-3.04 1.589-1.574.331-3.514.523-5.563.523zm-7.484-5.27c0 .827 3.35 1.499 7.484 1.499s7.484-.672 7.484-1.5v2.187c0 .826-3.35 1.498-7.484 1.498s-7.484-.672-7.484-1.498v-2.187zm15.52-2.301c2.555-.298 4.448-.879 4.448-1.523 0-.828-3.35-1.499-7.484-1.499s-7.484.671-7.484 1.499c0 .644 1.893 1.225 4.448 1.523.382.044.777.08 1.184.11.196.014.391.027.584.038.243.013.494.022.75.028.256-.006.507-.015.75-.028.193-.011.388-.024.584-.038.407-.03.802-.066 1.184-.11zM12 22.486c4.134 0 7.484-.672 7.484-1.5v-2.186c0 .826-3.35 1.498-7.484 1.498s-7.484-.672-7.484-1.498v2.186c0 .828 3.35 1.5 7.484 1.5z"/></svg>'
  },
  {
    name: 'Node.js',
    description: 'JavaScript en el servidor, rápido y escalable.',
    color: '#339933',
    gradient: 'linear-gradient(135deg, #339933, #2b7a2b)',
    icon: '<svg viewBox="0 0 24 24" fill="currentColor"><path d="M11.435.153l-9.37 5.43c-.35.203-.565.578-.565.984v10.866c0 .406.215.781.565.984l9.37 5.43c.35.203.78.203 1.13 0l9.37-5.43c.35-.203.565-.578.565-.984V6.567c0-.406-.215-.781-.565-.984L12.565.153c-.35-.203-.78-.203-1.13 0z"/></svg>'
  },
  {
    name: 'Python',
    description: 'Versátil, legible y el favorito para datos e IA.',
    color: '#3776ab',
    gradient: 'linear-gradient(135deg, #3776ab, #ffd43b)',
    icon: '<svg viewBox="0 0 24 24" fill="currentColor"><path d="M11.91 0C6.646 0 6.678 2.273 6.678 2.273l.005 2.315h5.332v.695H4.488S0 5.192 0 10.515c0 5.324 3.548 5.128 3.548 5.128H4.81v-2.468s-.154-2.945 2.874-2.945h4.96c.465 0 2.917-.038 2.917-2.832V3.357s.438-3.357-5.65-3.357zm-1.46 1.907c.489 0 .886.4.886.893 0 .492-.397.892-.886.892-.49 0-.886-.4-.886-.892 0-.493.396-.893.886-.893z"/></svg>'
  }
]
</script>

<template>
  <section id="technologies" class="technologies">
    <div class="container">
      <div class="section-header">
        <h2>Tecnologías</h2>
        <p>Aprende las tecnologías más demandadas por las empresas líderes del sector.</p>
      </div>

      <div class="technologies__grid">
        <article
          v-for="tech in technologies"
          :key="tech.name"
          class="tech-card"
        >
          <div class="tech-card__icon" :style="{ background: tech.gradient }">
            <div class="tech-card__icon-inner" v-html="tech.icon"></div>
          </div>
          <h3 class="tech-card__name">{{ tech.name }}</h3>
          <p class="tech-card__description">{{ tech.description }}</p>
        </article>
      </div>
    </div>
  </section>
</template>

<style scoped>
.technologies {
  background: var(--bg-secondary);
}

.technologies__grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: var(--space-6);
}

.tech-card {
  background: var(--bg-card);
  border: 1px solid var(--border-color);
  border-radius: var(--border-radius-lg);
  padding: var(--space-8);
  text-align: center;
  transition: all var(--transition-base);
}

.tech-card:hover {
  background: var(--bg-card-hover);
  border-color: var(--color-primary);
  transform: translateY(-4px);
  box-shadow: var(--shadow-glow);
}

.tech-card__icon {
  width: 64px;
  height: 64px;
  border-radius: var(--border-radius-md);
  display: flex;
  align-items: center;
  justify-content: center;
  margin: 0 auto var(--space-4);
  padding: var(--space-3);
  color: white;
  transition: transform var(--transition-base);
}

.tech-card:hover .tech-card__icon {
  transform: scale(1.1) rotate(-5deg);
}

.tech-card__icon-inner {
  width: 100%;
  height: 100%;
}

.tech-card__name {
  font-size: var(--text-xl);
  font-weight: var(--font-semibold);
  margin-bottom: var(--space-2);
}

.tech-card__description {
  font-size: var(--text-sm);
  color: var(--text-secondary);
  line-height: var(--line-height-relaxed);
}

@media (max-width: 968px) {
  .technologies__grid {
    grid-template-columns: repeat(3, 1fr);
  }
}

@media (max-width: 600px) {
  .technologies__grid {
    grid-template-columns: repeat(2, 1fr);
  }
}
</style>

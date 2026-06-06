<script setup>
import { ref } from 'vue'

const form = ref({
  name: '',
  email: '',
  message: ''
})

const errors = ref({
  name: '',
  email: '',
  message: ''
})

const isSubmitted = ref(false)

const validateForm = () => {
  let isValid = true
  errors.value = { name: '', email: '', message: '' }

  if (!form.value.name.trim()) {
    errors.value.name = 'El nombre es obligatorio'
    isValid = false
  } else if (form.value.name.trim().length < 2) {
    errors.value.name = 'El nombre debe tener al menos 2 caracteres'
    isValid = false
  }

  if (!form.value.email.trim()) {
    errors.value.email = 'El correo es obligatorio'
    isValid = false
  } else if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(form.value.email)) {
    errors.value.email = 'Ingresa un correo válido'
    isValid = false
  }

  if (!form.value.message.trim()) {
    errors.value.message = 'El mensaje es obligatorio'
    isValid = false
  } else if (form.value.message.trim().length < 10) {
    errors.value.message = 'El mensaje debe tener al menos 10 caracteres'
    isValid = false
  }

  return isValid
}

const handleSubmit = () => {
  if (validateForm()) {
    isSubmitted.value = true
    form.value = { name: '', email: '', message: '' }
    setTimeout(() => {
      isSubmitted.value = false
    }, 5000)
  }
}
</script>

<template>
  <section id="contact" class="contact">
    <div class="container">
      <div class="section-header">
        <h2>Contáctanos</h2>
        <p>¿Listo para empezar? Cuéntanos sobre ti y te guiaremos en tu camino.</p>
      </div>

      <div class="contact__wrapper">
        <div class="contact__info">
          <h3 class="contact__info-title">Hablemos</h3>
          <p class="contact__info-text">
            Responde tus dudas, te ayudamos a elegir el curso ideal y te acompañamos
            en cada paso de tu aprendizaje.
          </p>

          <div class="contact__details">
            <div class="contact__detail">
              <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                <path d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"/>
              </svg>
              <span>hola@devcode.academy</span>
            </div>
            <div class="contact__detail">
              <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                <path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0118 0z"/>
                <circle cx="12" cy="10" r="3"/>
              </svg>
              <span>Ciudad de México, MX</span>
            </div>
          </div>
        </div>

        <form class="contact__form" @submit.prevent="handleSubmit">
          <div class="form-group">
            <label for="name" class="form-label">Nombre</label>
            <input
              id="name"
              v-model="form.name"
              type="text"
              class="form-input"
              :class="{ 'form-input--error': errors.name }"
              placeholder="Tu nombre"
            />
            <span v-if="errors.name" class="form-error">{{ errors.name }}</span>
          </div>

          <div class="form-group">
            <label for="email" class="form-label">Correo Electrónico</label>
            <input
              id="email"
              v-model="form.email"
              type="email"
              class="form-input"
              :class="{ 'form-input--error': errors.email }"
              placeholder="tu@correo.com"
            />
            <span v-if="errors.email" class="form-error">{{ errors.email }}</span>
          </div>

          <div class="form-group">
            <label for="message" class="form-label">Mensaje</label>
            <textarea
              id="message"
              v-model="form.message"
              class="form-input form-textarea"
              :class="{ 'form-input--error': errors.message }"
              placeholder="Cuéntanos sobre tu experiencia y objetivos"
              rows="4"
            ></textarea>
            <span v-if="errors.message" class="form-error">{{ errors.message }}</span>
          </div>

          <button type="submit" class="btn btn-primary contact__submit">
            Enviar Mensaje
          </button>

          <div v-if="isSubmitted" class="contact__success">
            ¡Mensaje enviado con éxito! Te contactaremos pronto.
          </div>
        </form>
      </div>
    </div>
  </section>
</template>

<style scoped>
.contact__wrapper {
  display: grid;
  grid-template-columns: 1fr 1.5fr;
  gap: var(--space-12);
  align-items: start;
}

.contact__info-title {
  font-size: var(--text-2xl);
  font-weight: var(--font-bold);
  margin-bottom: var(--space-4);
}

.contact__info-text {
  font-size: var(--text-base);
  color: var(--text-secondary);
  line-height: var(--line-height-relaxed);
  margin-bottom: var(--space-8);
}

.contact__details {
  display: flex;
  flex-direction: column;
  gap: var(--space-4);
}

.contact__detail {
  display: flex;
  align-items: center;
  gap: var(--space-3);
  color: var(--text-secondary);
  font-size: var(--text-sm);
}

.contact__detail svg {
  color: var(--color-primary);
  flex-shrink: 0;
}

.contact__form {
  background: var(--bg-card);
  border: 1px solid var(--border-color);
  border-radius: var(--border-radius-lg);
  padding: var(--space-8);
}

.form-group {
  margin-bottom: var(--space-5);
}

.form-label {
  display: block;
  font-size: var(--text-sm);
  font-weight: var(--font-medium);
  margin-bottom: var(--space-2);
  color: var(--text-secondary);
}

.form-input {
  width: 100%;
  padding: var(--space-3) var(--space-4);
  background: var(--bg-secondary);
  border: 1px solid var(--border-color);
  border-radius: var(--border-radius-md);
  color: var(--text-primary);
  font-size: var(--text-base);
  transition: border-color var(--transition-base);
}

.form-input:focus {
  border-color: var(--color-primary);
  box-shadow: 0 0 0 3px var(--color-primary-light);
}

.form-input--error {
  border-color: #ff6b6b;
}

.form-textarea {
  resize: vertical;
  min-height: 100px;
}

.form-error {
  display: block;
  font-size: var(--text-xs);
  color: #ff6b6b;
  margin-top: var(--space-1);
}

.contact__submit {
  width: 100%;
  padding: var(--space-4);
  font-size: var(--text-base);
}

.contact__success {
  margin-top: var(--space-4);
  padding: var(--space-3) var(--space-4);
  background: rgba(0, 206, 201, 0.1);
  border: 1px solid var(--color-secondary);
  border-radius: var(--border-radius-md);
  color: var(--color-secondary);
  font-size: var(--text-sm);
  text-align: center;
  animation: fadeIn 0.3s ease;
}

@media (max-width: 768px) {
  .contact__wrapper {
    grid-template-columns: 1fr;
    gap: var(--space-8);
  }
}
</style>

<script setup lang="ts">
import { ref, computed } from 'vue'

const props = defineProps<{
  title: string
  github: string
  email: string
}>()

const copied = ref(false)

const ofuscatedEmail = computed(() => {
  const [local, domain] = props.email.split('@')
  return `${local} [at] ${domain.replace(/\./g, ' (.) ')}`
})

async function copyEmail() {
  try {
    await navigator.clipboard.writeText(props.email)
    copied.value = true
    setTimeout(() => (copied.value = false), 2000)
  } catch {
    // permissão de clipboard negada — falha silenciosa
  }
}
</script>

<template>
  <header class="hero">
    <h1 class="hero__title">{{ title }}</h1>
    <p class="hero__description">
      <slot />
    </p>
    <p class="hero__sub-title">
      <slot name="sub-title" />
    </p>
    <p class="hero__meta">
      <a
        class="link"
        target="_blank"
        rel="external noreferrer"
        :href="`https://github.com/${github}`"
      >
        github: <span class="link__mono"><strong class="highlight">@{{ github }}</strong></span>
      </a>
      <br />
      <button class="link email-btn" type="button" @click="copyEmail">
        <template v-if="copied">copiado!</template>
        <template v-else>
          email: <span class="link__mono"><strong class="highlight">{{ ofuscatedEmail }}</strong> (copy text)</span>
        </template>
      </button>
    </p>
  </header>
</template>

<style scoped>
.hero {
  background: #0a1512;
  color: #cbd5d1;
  font-family: 'JetBrains Mono', 'Fira Code', ui-monospace, monospace;
  text-align: center;
  padding: 4rem 1.5rem;
  border-radius: 8px;
}
.hero__title {
  font-size: 1.5rem;
  font-weight: 700;
  color: #ffffff;
  margin: 0 0 2rem;
  letter-spacing: 0.02em;
}
.hero__description {
  max-width: 640px;
  margin: 0 auto 2rem;
  line-height: 1.8;
}
.hero__sub-title {
  margin: 0 0 2rem;
  color: #e5e7eb;
}
.hero__meta {
  font-size: 0.95rem;
  line-height: 2;
}
.link {
  color: inherit;
  text-decoration: none;
  background: none;
  border: none;
  font: inherit;
  cursor: pointer;
  padding: 0;
}
.link:hover .highlight {
  text-decoration: underline;
}
.highlight {
  color: #f5a623;
  font-weight: 600;
}
@media (min-width: 640px) {
  .hero__title {
    font-size: 2rem;
  }
}
</style>

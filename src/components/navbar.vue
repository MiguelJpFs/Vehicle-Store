<template>
  <header class="navbar" :class="{ 'collection-navbar': variant === 'sticky' }">
    <div class="navbar-container">
      <a href="#" class="brand-logo" @click.prevent="navigateTo('home')">
        <span class="brand-top">YOUR</span>
        <span class="brand-bottom">BUSINESS</span>
      </a>

      <nav class="nav-links" :class="{ 'is-open': mobileMenuOpen }">
        <a
          href="#"
          class="nav-item"
          :class="{ 'is-active': activePage === 'home' && !activeAnchor }"
          @click.prevent="navigateTo('home')"
        >
          Inicio
        </a>

        <a
          v-for="link in navItems"
          :key="link.label"
          :href="link.href"
          class="nav-item"
          :class="{ 'is-active': isLinkActive(link) }"
          @click="handleNavClick($event, link)"
        >
          {{ link.label }}
        </a>
      </nav>

      <div class="nav-actions">
        <button
          type="button"
          class="lang-btn"
          aria-label="Change language"
          @click="$emit('toggle-lang')"
        >
          {{ lang }}
        </button>

        <a
          :href="ctaHref"
          class="btn-primary btn-nav"
          @click="handleCtaClick"
        >
          {{ ctaLabel }}
        </a>

        <button
          type="button"
          class="menu-toggle"
          aria-label="Toggle menu"
          @click="mobileMenuOpen = !mobileMenuOpen"
        >
          <span></span>
          <span></span>
        </button>
      </div>
    </div>
  </header>
</template>

<script setup>
import { ref } from 'vue'

const props = defineProps({
  activePage: {
    type: String,
    default: 'home'
  },
  activeAnchor: {
    type: String,
    default: ''
  },
  lang: {
    type: String,
    default: 'EN'
  },
  variant: {
    type: String,
    default: 'hero'
  },
  ctaLabel: {
    type: String,
    default: 'View collection'
  },
  ctaHref: {
    type: String,
    default: '#collection'
  },
  ctaTarget: {
    type: String,
    default: 'collection'
  }
})

const emit = defineEmits(['navigate', 'toggle-lang', 'cta-click'])

const mobileMenuOpen = ref(false)

// Primary navigation links shared across views
const navItems = [
  { label: 'Collection', href: '#collection', page: 'collection' },
  { label: 'The workshop', href: '#workshop', page: 'workshop' },
  { label: 'About us', href: '#about', page: 'about' },
  { label: 'Journal', href: '#journal', page: 'home', anchor: '#journal' }
]

// Highlight active page or section anchor
const isLinkActive = (link) => {
  if (link.page === 'collection' && props.activePage === 'collection') {
    return true
  }
  if (link.page === 'workshop' && props.activePage === 'workshop') {
    return true
  }
  if (link.page === 'about' && props.activePage === 'about') {
    return true
  }
  if (props.activePage === 'home' && link.anchor && props.activeAnchor === link.anchor) {
    return true
  }
  return false
}

const navigateTo = (page, anchor = null) => {
  mobileMenuOpen.value = false
  emit('navigate', { page, anchor })
}

const handleNavClick = (event, link) => {
  mobileMenuOpen.value = false

  if (link.page && link.page !== 'home') {
    event.preventDefault()
    navigateTo(link.page, link.anchor || null)
    return
  }

  if (link.anchor) {
    event.preventDefault()
    navigateTo('home', link.anchor)
  }
}

const handleCtaClick = (event) => {
  mobileMenuOpen.value = false
  if (props.ctaTarget) {
    event.preventDefault()
    navigateTo(props.ctaTarget)
    return
  }
  emit('cta-click', event)
}
</script>
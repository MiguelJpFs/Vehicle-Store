<template>
  <div class="hero-wrapper">
    <!-- Background image and dark gradient overlay toward the left -->
    <div class="hero-bg">
      <div class="hero-overlay"></div>
    </div>

    <!-- Navigation bar -->
    <header class="navbar">
      <div class="navbar-container">
        <a href="#" class="brand-logo">
          <span class="brand-top">YOUR</span>
          <span class="brand-bottom">BUSINESS</span>
        </a>

        <nav class="nav-links" :class="{ 'is-open': mobileMenuOpen }">
          <a
            v-for="link in navLinks"
            :key="link.label"
            :href="link.href"
            class="nav-item"
          >
            {{ link.label }}
          </a>
        </nav>

        <div class="nav-actions">
          <button class="lang-btn" @click="toggleLang" aria-label="Change language">
            {{ currentLang }}
          </button>
          <a href="#collection" class="btn-primary btn-nav">
            View collection
          </a>
          <button
            class="menu-toggle"
            @click="mobileMenuOpen = !mobileMenuOpen"
            aria-label="Toggle menu"
          >
            <span></span>
            <span></span>
          </button>
        </div>
      </div>
    </header>

    <!-- Main Hero content -->
    <main class="hero-content">
      <div class="hero-container">
        <div class="hero-text-block">
          <div class="eyebrow">
            <span class="eyebrow-line"></span>
            <span class="eyebrow-text">AUTOMOTIVE COLLECTION 2026 / 2027</span>
          </div>

          <h1 class="hero-title">
            DON'T JUST<br />
            LOOK AT IT.<br />
            FEEL IT.
          </h1>

          <p class="hero-description">
            Cars designed for the joy of driving. Design, mechanics, and emotion
            come together in a collection for those who live behind the wheel.
          </p>

          <div class="hero-cta-group">
            <a href="#collection" class="btn-primary btn-hero">
              Explore the collection
            </a>

            <button class="btn-ghost" @click="isVideoModalOpen = true">
              <svg
                class="play-icon"
                width="10"
                height="12"
                viewBox="0 0 10 12"
                fill="none"
                xmlns="http://www.w3.org/2000/svg"
              >
                <path
                  d="M1 1.5L8.5 6L1 10.5V1.5Z"
                  stroke="currentColor"
                  stroke-width="1.3"
                  stroke-linejoin="round"
                />
              </svg>
              <span>Watch the film</span>
            </button>
          </div>
        </div>

        <!-- Bottom highlights list with orange checkmarks -->
        <div class="hero-highlights">
          <div
            v-for="item in highlights"
            :key="item"
            class="highlight-item"
          >
            <svg
              class="check-icon"
              width="12"
              height="10"
              viewBox="0 0 12 10"
              fill="none"
              xmlns="http://www.w3.org/2000/svg"
            >
              <path
                d="M1 5L4.3 8.3L11 1.5"
                stroke="#E59858"
                stroke-width="1.4"
                stroke-linecap="round"
                stroke-linejoin="round"
              />
            </svg>
            <span>{{ item }}</span>
          </div>
        </div>
      </div>
    </main>

    <!-- Optional modal for "Watch the film" -->
    <div
      v-if="isVideoModalOpen"
      class="video-modal"
      @click.self="isVideoModalOpen = false"
    >
      <div class="video-modal-content">
        <button class="modal-close" @click="isVideoModalOpen = false">✕</button>
        <div class="video-placeholder">
          <p>Automotive Collection 2026 / 2027 — Official Film</p>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import './assets/css/hero.css'

// Reactive UI state
const currentLang = ref('EN')
const isVideoModalOpen = ref(false)
const mobileMenuOpen = ref(false)

// Primary navigation items
const navLinks = [
  { label: 'Collection', href: '#collection' },
  { label: 'The workshop', href: '#workshop' },
  { label: 'About us', href: '#about' },
  { label: 'Journal', href: '#journal' }
]

// Key value propositions displayed below the primary CTAs
const highlights = [
  'Personalized guidance',
  'Hand-picked cars',
  'Mechanical and styling expertise'
]

// Toggle language indicator between EN and ES
const toggleLang = () => {
  currentLang.value = currentLang.value === 'EN' ? 'ES' : 'EN'
}
</script>
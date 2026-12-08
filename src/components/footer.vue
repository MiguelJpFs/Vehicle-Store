<template>
  <footer class="site-footer">
    <div class="section-container">
      <div class="footer-top-grid">
        <div class="footer-brand-col">
          <a href="#" class="brand-logo" @click.prevent="emitNavigate('home')">
            <span class="brand-top">YOUR</span>
            <span class="brand-bottom">BUSINESS</span>
          </a>
          <p class="footer-tagline">
            Cars selected for those who live behind the wheel.
          </p>
          <p class="footer-coords">
            VENEZUELA · MARCA · 10°25′00″N 67°17′00″O
          </p>
        </div>

        <div class="footer-explore-col">
          <h3 class="footer-col-title">EXPLORE</h3>
          <ul class="footer-links-list">
            <li v-for="link in exploreLinks" :key="link.label">
              <a
                :href="link.href"
                class="footer-link"
                @click="handleLinkClick($event, link)"
              >
                {{ link.label }}
              </a>
            </li>
          </ul>
        </div>

        <div class="footer-company-col">
          <h3 class="footer-col-title">GARAGE</h3>
          <ul class="footer-links-list">
            <li v-for="link in companyLinks" :key="link.label">
              <a
                :href="link.href"
                class="footer-link"
                @click="handleLinkClick($event, link)"
              >
                {{ link.label }}
              </a>
            </li>
          </ul>
        </div>

        <div class="footer-contact-col">
          <h3 class="footer-col-title">FOLLOW THE WHEEL</h3>
          <a href="mailto:hola@yourbusiness.com" class="footer-email">
            hola@yourbusiness.com
          </a>

          <div class="footer-socials">
            <a href="#" class="social-icon-link" aria-label="Instagram" @click.prevent>
              <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6">
                <rect x="3" y="3" width="18" height="18" rx="5" />
                <circle cx="12" cy="12" r="4" />
                <circle cx="17.5" cy="6.5" r="1" fill="currentColor" stroke="none" />
              </svg>
            </a>
            <a href="#" class="social-icon-link" aria-label="Journal feed" @click.prevent>
              <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6">
                <rect x="4" y="4" width="16" height="16" rx="2" />
                <path d="M8 9h8M8 13h8M8 17h5" stroke-linecap="round" />
              </svg>
            </a>
          </div>

          <p class="footer-note">
            We drive with respect. We support those who bring the wheel to life.
          </p>
        </div>
      </div>

      <div class="footer-bottom-bar">
        <span class="footer-copyright-text">© 2026 MiguelJFP. All rights reserved.</span>

        <div class="footer-legal-links">
          <a href="#" class="footer-legal-link" @click.prevent>Privacy</a>
          <a href="#" class="footer-legal-link" @click.prevent>Terms and conditions</a>
          <a href="#" class="footer-legal-link" @click.prevent>Made by Miguelangel Flores (MiguelJFP) ↗</a>
        </div>
      </div>
    </div>
  </footer>
</template>

<script setup>
const emit = defineEmits(['navigate'])

const exploreLinks = [
  { label: 'Collection', href: '#collection', page: 'collection' },
  { label: 'Deliveries 2026 / 2027', href: '#collection', page: 'collection' },
  { label: 'Private selections', href: '#collection', page: 'collection' },
  { label: 'Field journal', href: '#journal', page: 'home', anchor: '#journal' }
]

const companyLinks = [
  { label: 'Our story', href: '#about', page: 'about' },
  { label: 'The cars', href: '#collection', page: 'collection' },
  { label: 'FAQs', href: '#faq', page: 'home', anchor: '#faq' },
  { label: 'Buying with purpose', href: '#workshop', page: 'workshop' }
]

const emitNavigate = (page, anchor = null) => {
  emit('navigate', { page, anchor })
}

const handleLinkClick = (event, link) => {
  if (link.page && link.page !== 'home') {
    event.preventDefault()
    emitNavigate(link.page, link.anchor || null)
    return
  }

  if (link.anchor) {
    event.preventDefault()
    emitNavigate('home', link.anchor)
  }
}
</script>
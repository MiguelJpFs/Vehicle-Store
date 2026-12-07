<template>
  <div class="page-wrapper">
    <!-- Top navigation bar -->
    <header class="navbar collection-navbar">
      <div class="navbar-container">
        <a href="#" class="brand-logo" @click.prevent="$emit('back-home')">
          <span class="brand-top">YOUR</span>
          <span class="brand-bottom">BUSINESS</span>
        </a>

        <nav class="nav-links" :class="{ 'is-open': mobileMenuOpen }">
          <a
            href="#"
            class="nav-item"
            @click.prevent="goHome"
          >
            Inicio
          </a>
          <a
            v-for="link in navLinks"
            :key="link.label"
            :href="link.href"
            class="nav-item"
            :class="{ 'is-active': link.active }"
            @click="handleNavClick($event, link)"
          >
            {{ link.label }}
          </a>
        </nav>

        <div class="nav-actions">
          <button class="lang-btn" @click="toggleLang" aria-label="Change language">
            {{ currentLang }}
          </button>
          <a href="#catalog-grid" class="btn-primary btn-nav">
            Book a drive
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

    <!-- Collection Page Header / Hero -->
    <section class="collection-hero">
      <div class="collection-hero-bg">
        <div class="collection-hero-overlay"></div>
      </div>

      <div class="section-container collection-hero-inner">
        <div class="eyebrow">
          <span class="eyebrow-line"></span>
          <span class="eyebrow-text">INVENTORY & CURATED SERIES 2026 / 2027</span>
        </div>

        <div class="collection-hero-grid">
          <div>
            <h1 class="collection-hero-title">
              THE COMPLETE<br />
              COLLECTION.
            </h1>
          </div>

          <div class="collection-hero-meta">
            <p class="collection-hero-desc">
              Every vehicle is inspected, documented, and tuned in our workshop before entering
              the floor. Filter by driving character, inspect full technical sheets, or schedule
              a private road session.
            </p>

            <div class="collection-hero-stats">
              <div class="hero-stat-pill">
                <span class="stat-number">06</span>
                <span class="stat-caption">VEHICLES IN STOCK</span>
              </div>
              <div class="hero-stat-pill">
                <span class="stat-number">03</span>
                <span class="stat-caption">CURATED SERIES</span>
              </div>
              <div class="hero-stat-pill">
                <span class="stat-number">100%</span>
                <span class="stat-caption">WORKSHOP CERTIFIED</span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Filter & Search Control Bar -->
    <section class="collection-controls-bar">
      <div class="section-container controls-bar-inner">
        <div class="filter-tabs" role="tablist" aria-label="Filter collection by series">
          <button
            v-for="cat in categories"
            :key="cat.id"
            class="filter-tab"
            :class="{ 'is-active': activeCategory === cat.id }"
            @click="activeCategory = cat.id"
          >
            <span>{{ cat.label }}</span>
            <span class="filter-count">{{ getCategoryCount(cat.id) }}</span>
          </button>
        </div>

        <div class="controls-right">
          <label class="availability-toggle">
            <input type="checkbox" v-model="onlyAvailable" />
            <span class="toggle-box"></span>
            <span>Available now only</span>
          </label>

          <div class="sort-select-wrap">
            <select v-model="sortBy" class="sort-select" aria-label="Sort vehicles">
              <option value="featured">Sort: Featured order</option>
              <option value="price-asc">Price: Low to High</option>
              <option value="price-desc">Price: High to Low</option>
              <option value="power-desc">Power: Highest HP</option>
            </select>
          </div>
        </div>
      </div>
    </section>

    <!-- Main Vehicle Catalog Grid -->
    <section id="catalog-grid" class="catalog-section">
      <div class="section-container">
        <div class="catalog-status-bar">
          <span class="catalog-results-text">
            Showing <strong>{{ filteredVehicles.length }}</strong> of {{ vehicles.length }} curated cars
          </span>
          <span class="catalog-note">ALL PRICES INCLUDE WORKSHOP INSPECTION & REGISTRATION</span>
        </div>

        <div v-if="filteredVehicles.length > 0" class="catalog-grid">
          <article
            v-for="car in filteredVehicles"
            :key="car.code"
            class="collection-card"
          >
            <div class="card-media">
              <img
                :src="car.image"
                :alt="car.title"
                class="card-media-img"
                loading="lazy"
                @error="handleImageError"
              />
              <div class="card-media-gradient"></div>
              <span class="card-badge">{{ car.badge }}</span>
              <span
                class="card-status-badge"
                :class="car.available ? 'status-available' : 'status-reserved'"
              >
                <span class="status-dot"></span>
                {{ car.available ? 'Available' : 'Reserved' }}
              </span>
              <span class="card-code">{{ car.code }} · {{ car.year }}</span>
            </div>

            <div class="card-body">
              <div class="card-title-row">
                <h2 class="card-title">{{ car.title }}</h2>
                <button
                  class="card-arrow-btn"
                  @click="openVehicleModal(car)"
                  :aria-label="'Inspect ' + car.title"
                >
                  ↗
                </button>
              </div>

              <p class="card-subtitle">{{ car.subtitle }}</p>

              <!-- Quick mechanical specs strip -->
              <div class="card-specs-strip">
                <div class="spec-cell">
                  <span class="spec-label">ENGINE</span>
                  <span class="spec-val">{{ car.engine }}</span>
                </div>
                <div class="spec-cell">
                  <span class="spec-label">POWER</span>
                  <span class="spec-val">{{ car.hp }} HP</span>
                </div>
                <div class="spec-cell">
                  <span class="spec-label">TRANSMISSION</span>
                  <span class="spec-val">{{ car.transmission }}</span>
                </div>
              </div>

              <div class="card-tags">
                <span class="tag-pill">{{ car.seriesLabel }}</span>
                <span class="tag-text">{{ car.mileage }}</span>
              </div>

              <div class="card-footer">
                <div class="price-block">
                  <span class="price-from">From</span>
                  <span class="price-amount">{{ formatPrice(car.price) }}</span>
                </div>

                <button class="card-detail-link" @click="openVehicleModal(car)">
                  Technical sheet →
                </button>
              </div>
            </div>
          </article>
        </div>

        <div v-else class="empty-catalog-state">
          <p>No vehicles match your current filter selection.</p>
          <button class="btn-primary btn-hero" @click="resetFilters">
            Reset all filters
          </button>
        </div>
      </div>
    </section>

    <!-- Series Comparison Table -->
    <section class="series-compare-section">
      <div class="section-container">
        <div class="compare-header">
          <div>
            <span class="section-eyebrow">02 / SERIES ARCHITECTURE</span>
            <h2 class="section-title">Three ways to live the road.</h2>
          </div>
          <p class="compare-header-copy">
            Compare the mechanical focus, driving posture, and intended terrain across our three core lines.
          </p>
        </div>

        <div class="compare-table-wrapper">
          <table class="compare-table">
            <thead>
              <tr>
                <th>ATTRIBUTE</th>
                <th>THE CLASSIC</th>
                <th>GRAND TOURER</th>
                <th>PERFORMANCE</th>
              </tr>
            </thead>
            <tbody>
              <tr>
                <td class="attr-col">Primary environment</td>
                <td>Coastal roads & Sunday drives</td>
                <td>Long-distance continental touring</td>
                <td>Mountain passes & track days</td>
              </tr>
              <tr>
                <td class="attr-col">Powerband & delivery</td>
                <td>Linear, mechanical & analog</td>
                <td>Effortless torque & high-speed poise</td>
                <td>Razor-sharp throttle & instant response</td>
              </tr>
              <tr>
                <td class="attr-col">Cabin character</td>
                <td>Heritage leather & tactile dials</td>
                <td>Acoustic insulation & tailored comfort</td>
                <td>Driver-focused cockpit & bucket seating</td>
              </tr>
              <tr>
                <td class="attr-col">Starting investment</td>
                <td class="highlight-cell">€ 89,000</td>
                <td class="highlight-cell">€ 129,000</td>
                <td class="highlight-cell">€ 189,000</td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>
    </section>

    <!-- Bespoke Sourcing Banner -->
    <section class="bespoke-section">
      <div class="section-container bespoke-grid">
        <div>
          <span class="section-eyebrow">03 / PRIVATE SEARCH MANDATE</span>
          <h2 class="section-title">
            Looking for a specific chassis, year or color?
          </h2>
          <p class="bespoke-desc">
            Our private sourcing desk locates, inspects, and imports off-market units tailored
            to your exact specification—complete with paint-depth readings, compression logs,
            and full provenance verification.
          </p>
        </div>

        <div class="bespoke-card">
          <div class="bespoke-card-top">
            <span class="bespoke-tag">BESPOKE COMMISSION</span>
            <span class="bespoke-time">2 – 6 WEEKS SEARCH</span>
          </div>
          <h3 class="bespoke-card-title">Request a private search</h3>
          <p class="bespoke-card-copy">
            Share the model, gearbox preference, and target budget with a specialist.
          </p>
          <a href="#private-request" class="btn-primary btn-hero" @click.prevent="openBespokeModal">
            Start a private mandate ↗
          </a>
        </div>
      </div>
    </section>

    <!-- Site footer -->
    <footer class="site-footer">
      <div class="section-container">
        <div class="footer-top-grid">
          <div class="footer-brand-col">
            <a href="#" class="brand-logo" @click.prevent="goHome">
              <span class="brand-top">YOUR</span>
              <span class="brand-bottom">BUSINESS</span>
            </a>
            <p class="footer-tagline">
              Cars selected for those who live behind the wheel.
            </p>
            <p class="footer-coords">
              PERÚ · MARCA · 48°51'N 2°21'E
            </p>
          </div>

          <div class="footer-explore-col">
            <h3 class="footer-col-title">EXPLORE</h3>
            <ul class="footer-links-list">
              <li v-for="link in footerExploreLinks" :key="link.label">
                <a :href="link.href" class="footer-link">{{ link.label }}</a>
              </li>
            </ul>
          </div>

          <div class="footer-company-col">
            <h3 class="footer-col-title">GARAGE</h3>
            <ul class="footer-links-list">
              <li v-for="link in footerCompanyLinks" :key="link.label">
                <a
                  :href="link.href"
                  class="footer-link"
                  @click="handleBackHomeLink($event, link)"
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
              <a href="#" class="social-icon-link" aria-label="Instagram">
                <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6">
                  <rect x="3" y="3" width="18" height="18" rx="5" />
                  <circle cx="12" cy="12" r="4" />
                  <circle cx="17.5" cy="6.5" r="1" fill="currentColor" stroke="none" />
                </svg>
              </a>
              <a href="#" class="social-icon-link" aria-label="Journal feed">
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
            <a href="#" class="footer-legal-link">Privacy</a>
            <a href="#" class="footer-legal-link">Terms and conditions</a>
            <a href="#" class="footer-legal-link">Made by Miguelangel Flores (MiguelJFP) ↗</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Technical Sheet & Test Drive Booking Modal -->
    <div
      v-if="selectedVehicle"
      class="vehicle-modal-backdrop"
      @click.self="selectedVehicle = null"
    >
      <div class="vehicle-modal">
        <button class="modal-close-btn" @click="selectedVehicle = null" aria-label="Close modal">
          ✕
        </button>

        <div class="vehicle-modal-grid">
          <div class="modal-media-col">
            <img
              :src="selectedVehicle.image"
              :alt="selectedVehicle.title"
              class="modal-car-img"
              @error="handleImageError"
            />
            <div class="modal-code-bar">
              <span>{{ selectedVehicle.code }} · {{ selectedVehicle.year }}</span>
              <span>{{ selectedVehicle.location }}</span>
            </div>
          </div>

          <div class="modal-info-col">
            <span class="section-eyebrow">{{ selectedVehicle.badge }}</span>
            <h2 class="modal-car-title">{{ selectedVehicle.title }}</h2>
            <p class="modal-car-subtitle">{{ selectedVehicle.subtitle }}</p>

            <div class="modal-specs-grid">
              <div class="modal-spec-item">
                <span class="spec-label">ENGINE</span>
                <span class="spec-val">{{ selectedVehicle.engine }}</span>
              </div>
              <div class="modal-spec-item">
                <span class="spec-label">OUTPUT</span>
                <span class="spec-val">{{ selectedVehicle.hp }} HP</span>
              </div>
              <div class="modal-spec-item">
                <span class="spec-label">0–100 KM/H</span>
                <span class="spec-val">{{ selectedVehicle.zeroToHundred }}</span>
              </div>
              <div class="modal-spec-item">
                <span class="spec-label">GEARBOX</span>
                <span class="spec-val">{{ selectedVehicle.transmission }}</span>
              </div>
              <div class="modal-spec-item">
                <span class="spec-label">MILEAGE</span>
                <span class="spec-val">{{ selectedVehicle.mileage }}</span>
              </div>
              <div class="modal-spec-item">
                <span class="spec-label">EXTERIOR</span>
                <span class="spec-val">{{ selectedVehicle.color }}</span>
              </div>
            </div>

            <div class="modal-price-row">
              <div>
                <span class="price-from">Certified price</span>
                <div class="modal-price-value">{{ formatPrice(selectedVehicle.price) }}</div>
              </div>

              <button
                v-if="!bookingConfirmed"
                class="btn-primary btn-hero"
                @click="bookingConfirmed = true"
              >
                Request test drive ↗
              </button>
              <span v-else class="booking-confirmed-msg">
                ✓ Request registered. A specialist will contact you shortly.
              </span>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { computed, ref } from 'vue'
import '../css/base.css'
import '../css/hero.css'
import '../css/sections.css'
import '../css/pages/collection.css'

const emit = defineEmits(['back-home'])

const assetPath = (path) => encodeURI(path)

const currentLang = ref('EN')
const mobileMenuOpen = ref(false)
const activeCategory = ref('all')
const onlyAvailable = ref(false)
const sortBy = ref('featured')
const selectedVehicle = ref(null)
const bookingConfirmed = ref(false)

const navLinks = [
  { label: 'Collection', href: '#catalog-grid', active: true },
  { label: 'The workshop', href: '#workshop', active: false, backHome: true },
  { label: 'About us', href: '#about', active: false, backHome: true },
  { label: 'Journal', href: '#journal', active: false, backHome: true }
]

const categories = [
  { id: 'all', label: 'All cars' },
  { id: 'classic', label: 'The classic' },
  { id: 'tourer', label: 'Grand tourer' },
  { id: 'performance', label: 'Performance' }
]

const vehicles = [
  {
    code: 'YB / 01',
    series: 'classic',
    seriesLabel: 'The classic',
    badge: 'THE PERFECT START',
    title: 'Heritage Coupé 3.2',
    subtitle: 'Timeless design · air-cooled character · city and coastal road',
    year: '1988',
    engine: '3.2L Flat-6',
    hp: 231,
    zeroToHundred: '6.1 s',
    transmission: '5-Speed Manual',
    mileage: '64,200 km',
    color: 'Slate Grey Metallic',
    location: 'Main Garage · Bay 01',
    price: 89000,
    available: true,
    image: assetPath('/img/catalog/catalog - 1.png')
  },
  {
    code: 'YB / 02',
    series: 'tourer',
    seriesLabel: 'Grand tourer',
    badge: "THE WORKSHOP'S CHOICE",
    title: 'V8 Vantage Touring',
    subtitle: 'Long trips · secondary roads · comfort and effortless torque',
    year: '2021',
    engine: '4.0L Twin-Turbo V8',
    hp: 510,
    zeroToHundred: '3.6 s',
    transmission: '8-Speed ZF',
    mileage: '18,400 km',
    color: 'Silver Birch',
    location: 'Main Garage · Bay 02',
    price: 129000,
    available: true,
    image: assetPath('/img/catalog/catalog - 2.png')
  },
  {
    code: 'YB / 03',
    series: 'performance',
    seriesLabel: 'Performance',
    badge: 'FOR THOSE WHO WANT MORE',
    title: 'GT3 Clubsport RS',
    subtitle: 'Track · mountain · intense driving · instant throttle response',
    year: '2023',
    engine: '4.0L Naturally Aspirated',
    hp: 518,
    zeroToHundred: '3.2 s',
    transmission: '6-Speed GT Sport',
    mileage: '6,900 km',
    color: 'Obsidian Black',
    location: 'Main Garage · Bay 03',
    price: 189000,
    available: true,
    image: assetPath('/img/catalog/catalog - 3.png')
  },
  {
    code: 'YB / 04',
    series: 'classic',
    seriesLabel: 'The classic',
    badge: 'COLLECTOR SPEC',
    title: '280 SL Pagoda Roadster',
    subtitle: 'Open-top poise · mechanical injection · pure Sunday elegance',
    year: '1970',
    engine: '2.8L Inline-6',
    hp: 170,
    zeroToHundred: '8.8 s',
    transmission: '4-Speed Manual',
    mileage: '51,000 km',
    color: 'Anthracite Dark',
    location: 'Main Garage · Vault',
    price: 114000,
    available: true,
    image: assetPath('/img/catalog/catalog - 4.png')
  },
  {
    code: 'YB / 05',
    series: 'tourer',
    seriesLabel: 'Grand tourer',
    badge: 'CONTINENTAL EDITION',
    title: 'GT12 Berlina Lusso',
    subtitle: 'Hand-stitched leather · naturally aspirated V12 · grand scale',
    year: '2019',
    engine: '6.0L V12',
    hp: 580,
    zeroToHundred: '3.9 s',
    transmission: '8-Speed Auto',
    mileage: '24,100 km',
    color: 'Espresso Bronze',
    location: 'Main Garage · Bay 04',
    price: 154000,
    available: false,
    image: assetPath('/img/catalog/catalog - 5.png')
  },
  {
    code: 'YB / 06',
    series: 'performance',
    seriesLabel: 'Performance',
    badge: 'LIMITED ALLOCATION',
    title: 'Stradale Scuderia V8',
    subtitle: 'Carbon ceramic brakes · telemetry pack · razor-sharp chassis',
    year: '2022',
    engine: '3.9L V8',
    hp: 620,
    zeroToHundred: '2.9 s',
    transmission: '7-Speed Dual-Clutch',
    mileage: '9,300 km',
    color: 'Grigio Titanio',
    location: 'Main Garage · Bay 05',
    price: 215000,
    available: true,
    image: assetPath('/img/catalog/catalog - 6.png')
  }
]

const footerExploreLinks = [
  { label: 'Collection', href: '#catalog-grid' },
  { label: 'Deliveries 2026 / 2027', href: '#catalog-grid' },
  { label: 'Private selections', href: '#private-request' },
  { label: 'Field journal', href: '#catalog-grid' }
]

const footerCompanyLinks = [
  { label: 'Our story', href: '#about', backHome: true },
  { label: 'The cars', href: '#catalog-grid', backHome: false },
  { label: 'FAQs', href: '#faq', backHome: true },
  { label: 'Buying with purpose', href: '#workshop', backHome: true }
]

const filteredVehicles = computed(() => {
  let list = [...vehicles]

  if (activeCategory.value !== 'all') {
    list = list.filter((car) => car.series === activeCategory.value)
  }

  if (onlyAvailable.value) {
    list = list.filter((car) => car.available)
  }

  if (sortBy.value === 'price-asc') {
    list.sort((a, b) => a.price - b.price)
  } else if (sortBy.value === 'price-desc') {
    list.sort((a, b) => b.price - a.price)
  } else if (sortBy.value === 'power-desc') {
    list.sort((a, b) => b.hp - a.hp)
  }

  return list
})

const getCategoryCount = (categoryId) => {
  if (categoryId === 'all') return vehicles.length
  return vehicles.filter((v) => v.series === categoryId).length
}

const formatPrice = (value) => {
  return '€ ' + value.toLocaleString('en-US')
}

const goHome = () => {
  mobileMenuOpen.value = false
  emit('back-home')
  window.scrollTo({ top: 0, behavior: 'smooth' })
}

const handleNavClick = (event, link) => {
  mobileMenuOpen.value = false
  if (link.backHome) {
    event.preventDefault()
    emit('back-home')
  }
}

const handleBackHomeLink = (event, link) => {
  if (link.backHome) {
    event.preventDefault()
    emit('back-home')
  }
}

const toggleLang = () => {
  currentLang.value = currentLang.value === 'EN' ? 'ES' : 'EN'
}

const resetFilters = () => {
  activeCategory.value = 'all'
  onlyAvailable.value = false
  sortBy.value = 'featured'
}

const openVehicleModal = (car) => {
  bookingConfirmed.value = false
  selectedVehicle.value = car
}

const openBespokeModal = () => {
  openVehicleModal({
    code: 'YB / BESPOKE',
    badge: 'PRIVATE SEARCH MANDATE',
    title: 'Custom Chassis Commission',
    subtitle: 'Tailored sourcing · full mechanical inspection · worldwide delivery',
    year: '2026 / 2027',
    engine: 'Client Specification',
    hp: 'Custom',
    zeroToHundred: '—',
    transmission: 'Manual / Automatic',
    mileage: 'Verified Low km',
    color: 'To Order',
    location: 'Your Business Desk',
    price: 95000
  })
}

const handleImageError = (event) => {
  event.target.style.display = 'none'
}
</script>
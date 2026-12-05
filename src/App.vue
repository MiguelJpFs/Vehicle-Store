<template>
  <div class="page-wrapper">
    <!-- Hero and navigation section -->
    <div class="hero-wrapper">
      <div class="hero-bg">
        <div class="hero-overlay"></div>
      </div>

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
              @click="mobileMenuOpen = false"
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
    </div>

    <!-- Section 01: Brand story and metrics -->
    <section id="about" class="story-section">
      <div class="section-container">
        <div class="story-top-grid">
          <div>
            <span class="section-eyebrow">01 / IT'S NOT JUST A CAR. IT'S A STORY.</span>
            <p class="story-lead-note">
              We were born to find cars worth driving. We exist to make every journey an experience.
            </p>
          </div>

          <div>
            <h2 class="story-headline">
              Some cars aren't just looked at. They're felt from behind the wheel.
            </h2>
            <p class="story-body">
              We're not just looking for a car. We're looking for an experience. Design, mechanics,
              character, and emotion come together in a collection for those who live behind the wheel.
            </p>
          </div>
        </div>

        <div class="metrics-grid">
          <div v-for="metric in metrics" :key="metric.label" class="metric-item">
            <div class="metric-value">{{ metric.value }}</div>
            <div class="metric-label">{{ metric.label }}</div>
          </div>
        </div>
      </div>
    </section>

    <!-- Section 02: Curated collections -->
    <section id="collection" class="collections-section">
      <div class="section-container">
        <div class="collections-header">
          <div>
            <span class="section-eyebrow">02 / CHOOSE YOUR NEXT CAR</span>
            <h2 class="section-title">
              Three collections. A<br />
              thousand ways to drive.
            </h2>
          </div>

          <p class="collections-header-copy">
            From an elegant classic to a road car with personality. Find the vehicle that best defines you.
          </p>
        </div>

        <div class="collections-grid">
          <article
            v-for="item in collections"
            :key="item.code"
            class="collection-card"
          >
            <div class="card-media">
              <img
                :src="item.image"
                :alt="item.title"
                class="card-media-img"
                loading="lazy"
                @error="handleImageError"
              />
              <div class="card-media-gradient"></div>
              <span class="card-badge">{{ item.badge }}</span>
              <span class="card-code">{{ item.code }}</span>
            </div>

            <div class="card-body">
              <div class="card-title-row">
                <h3 class="card-title">{{ item.title }}</h3>
                <a href="#visits" class="card-arrow" :aria-label="'Explore ' + item.title">↗</a>
              </div>

              <p class="card-subtitle">{{ item.subtitle }}</p>

              <div class="card-tags">
                <span class="tag-pill">{{ item.primaryTag }}</span>
                <span class="tag-text">{{ item.secondaryTag }}</span>
              </div>

              <div class="card-footer">
                <div class="price-block">
                  <span class="price-from">From</span>
                  <span class="price-amount">{{ item.price }}</span>
                </div>
                <span class="price-note">base price</span>
              </div>
            </div>
          </article>
        </div>

        <p class="collections-footnote">
          Your style, your budget, your use? We also create personalized selections.
        </p>
      </div>
    </section>

    <!-- Cinematic road film banner -->
    <section class="cinematic-banner">
      <img
        :src="roadBannerImage"
        alt="Road driving film banner"
        class="cinematic-bg-img"
        loading="lazy"
        @error="handleImageError"
      />
      <div class="cinematic-overlay"></div>

      <button
        class="cinematic-play-btn"
        @click="isVideoModalOpen = true"
        aria-label="Play road film"
      >
        <svg width="14" height="16" viewBox="0 0 10 12" fill="none">
          <path
            d="M1 1.5L8.5 6L1 10.5V1.5Z"
            stroke="currentColor"
            stroke-width="1.3"
            stroke-linejoin="round"
          />
        </svg>
      </button>

      <div class="cinematic-bottom">
        <div class="section-container cinematic-bottom-inner">
          <div>
            <span class="section-eyebrow">LESS NOISE. MORE WHEEL.</span>
            <h2 class="cinematic-title">
              Sometimes the best trip is the one<br />
              you don't plan.
            </h2>
          </div>

          <span class="cinematic-tag">THE WHEEL, UNFILTERED</span>
        </div>
      </div>
    </section>

    <!-- Section 03: How we drive -->
    <section id="workshop" class="workshop-section">
      <div class="section-container">
        <div class="workshop-grid">
          <div class="workshop-media-col">
            <div class="workshop-photo-frame">
              <img
                :src="workshopImage"
                alt="Specialist inspecting classic coupe in Velvet Garage"
                class="workshop-photo-img"
                loading="lazy"
                @error="handleImageError"
              />
            </div>
            <div class="workshop-caption-bar">
              <span>PASSION IN EVERY DETAIL.</span>
              <span>VELVET GARAGE</span>
            </div>
          </div>

          <div class="workshop-content-col">
            <span class="section-eyebrow">03 / HOW WE DRIVE</span>
            <h2 class="section-title">
              Real cars. Well<br />
              accompanied.
            </h2>
            <p class="workshop-intro">
              What matters is the car, not the paperwork. We handle the essentials so you can focus on driving.
            </p>

            <div class="pillars-list">
              <div v-for="pillar in drivingPillars" :key="pillar.title" class="pillar-item">
                <!-- Steering wheel icon -->
                <svg
                  v-if="pillar.icon === 'car'"
                  class="pillar-icon"
                  viewBox="0 0 24 24"
                  fill="none"
                  stroke="currentColor"
                  stroke-width="1.5"
                >
                  <circle cx="12" cy="12" r="9" />
                  <circle cx="12" cy="12" r="2.5" />
                  <path d="M12 3v6.5M3.8 15.5l5.8-2.3M20.2 15.5l-5.8-2.3" />
                </svg>

                <!-- Specialists icon -->
                <svg
                  v-else-if="pillar.icon === 'people'"
                  class="pillar-icon"
                  viewBox="0 0 24 24"
                  fill="none"
                  stroke="currentColor"
                  stroke-width="1.5"
                >
                  <circle cx="12" cy="12" r="9" />
                  <path d="M8.5 14.5c1 1.3 2.2 2 3.5 2s2.5-.7 3.5-2" stroke-linecap="round" />
                  <circle cx="9" cy="10" r="1" fill="currentColor" />
                  <circle cx="15" cy="10" r="1" fill="currentColor" />
                </svg>

                <!-- Shield icon -->
                <svg
                  v-else
                  class="pillar-icon"
                  viewBox="0 0 24 24"
                  fill="none"
                  stroke="currentColor"
                  stroke-width="1.5"
                >
                  <path d="M12 3l7 3v6c0 4.5-3 7.8-7 9-4-1.2-7-4.5-7-9V6l7-3z" />
                  <path d="M9 12l2 2 4-4" stroke-linecap="round" stroke-linejoin="round" />
                </svg>

                <div>
                  <h3 class="pillar-title">{{ pillar.title }}</h3>
                  <p class="pillar-desc">{{ pillar.description }}</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Section 04: Visits and test drives -->
    <section id="visits" class="schedule-section">
      <div class="section-container">
        <div class="schedule-header">
          <div>
            <span class="section-eyebrow">04 / THE TIME TO DRIVE</span>
            <h2 class="section-title">Meet it. Test it. Choose it.</h2>
          </div>

          <span class="schedule-side-label">VISITS AND TEST DRIVES</span>
        </div>

        <div class="schedule-table">
          <div class="schedule-table-head">
            <span>FORMAT</span>
            <span>COLLECTION</span>
            <span>DURATION</span>
            <span>AVAILABILITY</span>
            <span></span>
          </div>

          <a
            v-for="slot in visitFormats"
            :key="slot.format"
            href="#visits"
            class="schedule-row"
            @click.prevent="selectVisit(slot)"
          >
            <span class="col-format">{{ slot.format }}</span>
            <span class="col-collection">{{ slot.collection }}</span>
            <span class="col-duration">{{ slot.duration }}</span>
            <span class="col-availability">
              <span class="availability-dot"></span>
              {{ slot.availability }}
            </span>
            <span class="col-action">↗</span>
          </a>
        </div>

        <div class="schedule-footer">
          <p class="schedule-footnote">
            Find your next car with personalized guidance. Visits and test drives by appointment.
          </p>
          <a href="#visits" class="link-arrow">
            <span>View all deliveries</span>
            <span>↗</span>
          </a>
        </div>
      </div>
    </section>

    <!-- Optional film modal -->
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
import './assets/css/sections.css'

// Helper to encode paths containing spaces inside public/img
const assetPath = (path) => encodeURI(path)

// Reactive UI state
const currentLang = ref('EN')
const isVideoModalOpen = ref(false)
const mobileMenuOpen = ref(false)
const selectedSlot = ref(null)

// Informative section image paths
const roadBannerImage = assetPath('/img/informative/informative - 1.png')
const workshopImage = assetPath('/img/informative/informative - 2.png')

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

// Section 01 metrics
const metrics = [
  { value: '100%', label: 'Curated selection' },
  { value: 'Bespoke', label: 'Unique cars' },
  { value: '4 wheels', label: 'Design and mechanics' },
  { value: 'No rush', label: 'Personal experience' }
]

// Section 02 vehicle collections
const collections = [
  {
    code: 'VG / 01',
    badge: 'THE PERFECT START',
    title: 'The classic',
    subtitle: 'Timeless design · smooth mechanics · city and road',
    primaryTag: 'Classic coupés',
    secondaryTag: 'Timeless design',
    price: '€ 89,000',
    image: assetPath('/img/catalog/catalog - 1.png')
  },
  {
    code: 'VG / 02',
    badge: "THE WORKSHOP'S CHOICE",
    title: 'Grand tourer',
    subtitle: 'Long trips · secondary roads · comfort and character',
    primaryTag: 'Grand tourer',
    secondaryTag: 'Comfort and power',
    price: '€ 129,000',
    image: assetPath('/img/catalog/catalog - 2.png')
  },
  {
    code: 'VG / 03',
    badge: 'FOR THOSE WHO WANT MORE',
    title: 'Performance',
    subtitle: 'Track · mountain · intense driving · instant response',
    primaryTag: 'Sports cars',
    secondaryTag: 'Precision at the wheel',
    price: '€ 189,000',
    image: assetPath('/img/catalog/catalog - 3.png')
  }
]

// Section 03 driving pillars
const drivingPillars = [
  {
    icon: 'car',
    title: 'The right car. No complications.',
    description: 'Cars selected for their character, condition, and ability to make every trip memorable.'
  },
  {
    icon: 'people',
    title: 'People who understand cars. Real processes.',
    description: 'Specialists who speak your language and know mechanics, style, and paperwork, so every step is clear.'
  },
  {
    icon: 'shield',
    title: 'You decide. We take care of the rest.',
    description: 'Documentation, review, delivery, and support. Every detail is designed so you can focus on driving.'
  }
]

// Section 04 visit and test drive formats
const visitFormats = [
  {
    format: 'Showroom visit',
    collection: 'The classic',
    duration: '45 min',
    availability: '3 units available'
  },
  {
    format: 'Test drive',
    collection: 'Grand tourer',
    duration: '60 min',
    availability: '2 units available'
  },
  {
    format: 'Specialist session',
    collection: 'Performance',
    duration: '60 min',
    availability: '4 units available'
  },
  {
    format: 'Personalized selection',
    collection: 'Grand tourer',
    duration: 'Bespoke',
    availability: '6 units available'
  }
]

// Toggle language code between EN and ES
const toggleLang = () => {
  currentLang.value = currentLang.value === 'EN' ? 'ES' : 'EN'
}

// Store the selected visit slot
const selectVisit = (slot) => {
  selectedSlot.value = slot
}

// Hide broken image element if file extension differs (e.g. .jpg vs .png)
const handleImageError = (event) => {
  event.target.style.display = 'none'
}
</script>
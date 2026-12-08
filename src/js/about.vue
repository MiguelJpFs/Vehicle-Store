<template>
  <div class="page-wrapper">
    <!-- Shared navigation bar -->
    <Navbar
      active-page="about"
      :lang="lang"
      variant="sticky"
      cta-label="View collection"
      cta-href="#collection"
      cta-target="collection"
      @navigate="$emit('navigate', $event)"
      @toggle-lang="$emit('toggle-lang')"
    />

    <!-- About Page Hero -->
    <section class="about-hero">
      <div class="about-hero-bg">
        <div class="about-hero-overlay"></div>
      </div>

      <div class="section-container about-hero-inner">
        <div class="eyebrow">
          <span class="eyebrow-line"></span>
          <span class="eyebrow-text">OUR STORY · PHILOSOPHY · CURATION</span>
        </div>

        <div class="about-hero-grid">
          <div>
            <h1 class="about-hero-title">
              BUILT FOR<br />
              THOSE WHO<br />
              DRIVE.
            </h1>
          </div>

          <div class="about-hero-meta">
            <p class="about-hero-desc">
              We started with a simple conviction: a great car is defined by how it
              communicates through the steering wheel, not by spec-sheet hype. Every unit we
              curate carries documented history, honest mechanics, and unmistakable character.
            </p>

            <div class="about-hero-stats">
              <div class="hero-stat-pill">
                <span class="stat-number">2018</span>
                <span class="stat-caption">FOUNDED IN GARAGE</span>
              </div>
              <div class="hero-stat-pill">
                <span class="stat-number">100%</span>
                <span class="stat-caption">PROVENANCE VERIFIED</span>
              </div>
              <div class="hero-stat-pill">
                <span class="stat-number">03</span>
                <span class="stat-caption">CORE SERIES</span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Section 01: Manifesto & Editorial Split -->
    <section id="manifesto" class="about-manifesto-section">
      <div class="section-container about-split-grid">
        <div class="about-media-col">
          <div class="about-photo-frame about-photo-frame--natural">
            <img
              :src="manifestoImage"
              alt="Workshop specialist inspecting a classic coupe in the garage"
              class="about-photo-img about-photo-img--natural"
              loading="lazy"
              @error="handleImageError"
            />
          </div>
          <div class="about-caption-bar">
            <span>MECHANICAL HONESTY FIRST.</span>
            <span>VENEZUELA · MARCA · 10°25′00″N 67°17′00″O</span>
          </div>
        </div>

        <div class="about-copy-col">
          <span class="section-eyebrow">01 / WHY WE EXIST</span>
          <h2 class="section-title">
            It's not just a car.<br />
            It's a story worth keeping.
          </h2>
          <p class="about-lead-text">
            We were born to find cars worth driving. We exist to make every journey an experience
            that stays with you long after the engine cools down.
          </p>
          <p class="about-body-text">
            Instead of high-volume turnover, we focus on low-production classics, analog grand
            tourers, and driver-focused performance machines. Every car passes through our bays
            before it ever reaches the floor—so transparency comes standard.
          </p>

          <div class="about-values-list">
            <div
              v-for="value in coreValues"
              :key="value.code"
              class="about-value-row"
            >
              <span class="value-code">{{ value.code }}</span>
              <div>
                <h3 class="value-title">{{ value.title }}</h3>
                <p class="value-desc">{{ value.description }}</p>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Section 02: Milestones & Timeline -->
    <section id="milestones" class="about-timeline-section">
      <div class="section-container">
        <div class="about-timeline-header">
          <div>
            <span class="section-eyebrow">02 / THE ROAD SO FAR</span>
            <h2 class="section-title">A decade of selecting with purpose.</h2>
          </div>
          <p class="about-timeline-copy">
            From a two-bay private restoration space to an international sourcing and certification desk.
          </p>
        </div>

        <div class="timeline-grid">
          <article
            v-for="step in milestones"
            :key="step.year"
            class="timeline-card"
          >
            <div class="timeline-top">
              <span class="timeline-year">{{ step.year }}</span>
              <span class="timeline-tag">{{ step.tag }}</span>
            </div>
            <h3 class="timeline-title">{{ step.title }}</h3>
            <p class="timeline-desc">{{ step.description }}</p>
          </article>
        </div>
      </div>
    </section>

    <!-- Section 03: Bottom Conversion Strip -->
    <section class="about-cta-section">
      <div class="section-container about-cta-box">
        <div>
          <span class="section-eyebrow">03 / STEP INSIDE THE GARAGE</span>
          <h2 class="section-title">Meet the cars and the people behind them.</h2>
        </div>

        <div class="about-cta-actions">
          <button
            type="button"
            class="btn-primary btn-hero"
            @click="$emit('navigate', { page: 'collection' })"
          >
            Explore collection ↗
          </button>
          <button
            type="button"
            class="btn-secondary-outline"
            @click="$emit('navigate', { page: 'workshop' })"
          >
            Visit the workshop
          </button>
        </div>
      </div>
    </section>

    <!-- Shared site footer -->
    <Footer @navigate="$emit('navigate', $event)" />
  </div>
</template>

<script setup>
import Navbar from '../components/navbar.vue'
import Footer from '../components/footer.vue'
import '../css/base.css'
import '../css/hero.css'
import '../css/sections.css'
import '../css/pages/about.css'

defineProps({
  lang: {
    type: String,
    default: 'EN'
  }
})

defineEmits(['navigate', 'toggle-lang'])

// Encode image paths with spaces inside public/img
const assetPath = (path) => encodeURI(path)

// Featured vertical editorial image for the manifesto split
const manifestoImage = assetPath('/img/about/about - 1.png')

// Guiding principles behind vehicle curation
const coreValues = [
  {
    code: '01',
    title: 'Character over trends',
    description: 'We select cars with tactile steering, mechanical balance, and timeless proportions.'
  },
  {
    code: '02',
    title: 'Documented integrity',
    description: 'Full paint-depth logs, compression tests, and verified ownership records before listing.'
  },
  {
    code: '03',
    title: 'Unrushed guidance',
    description: 'Private showroom appointments and tailored road routes so you choose with complete clarity.'
  }
]

// Historical milestones of the garage
const milestones = [
  {
    year: '2018',
    tag: 'ORIGINS',
    title: 'First private curation bay',
    description: 'Opened with two lifts dedicated to inspecting and preserving air-cooled classics for local collectors.'
  },
  {
    year: '2021',
    tag: 'EXPANSION',
    title: 'Grand Tourer & Performance lines',
    description: 'Expanded sourcing across Europe and Latin America to include modern analog GTs and track-ready coupés.'
  },
  {
    year: '2024',
    tag: 'CERTIFICATION',
    title: '120-Point Workshop Protocol',
    description: 'Standardized our in-house mechanical audit, telemetry check, and 24-month coverage program.'
  },
  {
    year: '2026',
    tag: 'TODAY',
    title: 'Bespoke Private Mandates',
    description: 'Direct chassis search, international logistics, and curated deliveries for drivers worldwide.'
  }
]

// Hide broken image element if file extension differs
const handleImageError = (event) => {
  event.target.style.display = 'none'
}
</script>
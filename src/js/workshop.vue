<template>
  <div class="page-wrapper">
    <!-- Shared navigation bar -->
    <Navbar
      active-page="workshop"
      :lang="lang"
      variant="sticky"
      cta-label="Book inspection"
      cta-href="#inspection-protocol"
      cta-target=""
      @navigate="$emit('navigate', $event)"
      @toggle-lang="$emit('toggle-lang')"
      @cta-click="scrollToInspection"
    />

    <!-- Workshop Page Hero -->
    <section class="workshop-hero">
      <div class="workshop-hero-bg">
        <div class="workshop-hero-overlay"></div>
      </div>

      <div class="section-container workshop-hero-inner">
        <div class="eyebrow">
          <span class="eyebrow-line"></span>
          <span class="eyebrow-text">TECHNICAL BAY · PROVENANCE · TUNING</span>
        </div>

        <div class="workshop-hero-grid">
          <div>
            <h1 class="workshop-hero-title">
              THE<br />
              WORKSHOP.
            </h1>
          </div>

          <div class="workshop-hero-meta">
            <p class="workshop-hero-desc">
              Every chassis enters our bays for a multi-point mechanical audit, paint-depth
              verification, and road calibration before receiving certification. No shortcuts,
              no guesswork—just measurable mechanical integrity.
            </p>

            <div class="workshop-hero-stats">
              <div class="hero-stat-pill">
                <span class="stat-number">120+</span>
                <span class="stat-caption">CHECKLIST POINTS</span>
              </div>
              <div class="hero-stat-pill">
                <span class="stat-number">05</span>
                <span class="stat-caption">DEDICATED BAYS</span>
              </div>
              <div class="hero-stat-pill">
                <span class="stat-number">24M</span>
                <span class="stat-caption">WARRANTY COVERAGE</span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Section 01: Core Pillars & Bay Capabilities -->
    <section id="inspection-protocol" class="workshop-bays-section">
      <div class="section-container">
        <div class="workshop-section-header">
          <div>
            <span class="section-eyebrow">01 / MECHANICAL & STYLING STANDARDS</span>
            <h2 class="section-title">How every car is prepared.</h2>
          </div>
          <p class="workshop-header-copy">
            From classic carburetion and flat-six compression to modern chassis telemetry and paint preservation.
          </p>
        </div>

        <div class="workshop-pillars-grid">
          <article
            v-for="station in workshopStations"
            :key="station.code"
            class="workshop-station-card"
          >
            <div class="station-top-row">
              <span class="station-code">{{ station.code }}</span>
              <span class="station-bay">{{ station.bay }}</span>
            </div>

            <h3 class="station-title">{{ station.title }}</h3>
            <p class="station-desc">{{ station.description }}</p>

            <ul class="station-checklist">
              <li v-for="point in station.checks" :key="point">
                <span class="check-bullet">✓</span>
                <span>{{ point }}</span>
              </li>
            </ul>
          </article>
        </div>
      </div>
    </section>

    <!-- Section 02: Specialist Team & Live Bay Showcase -->
    <section id="specialists" class="workshop-team-section">
      <div class="section-container workshop-split-grid">
        <div class="workshop-visual-col">
          <div class="workshop-frame-box">
            <img
              :src="featuredBayImage"
              alt="Workshop bay vehicle inspection"
              class="workshop-frame-img"
              loading="lazy"
              @error="handleImageError"
            />
          </div>
          <div class="workshop-frame-caption">
            <span>BAY 01 – 05 · DIAGNOSTICS & DETAILING</span>
            <span>YOUR BUSINESS GARAGE</span>
          </div>
        </div>

        <div class="workshop-details-col">
          <span class="section-eyebrow">02 / PEOPLE BEHIND THE WRENCH</span>
          <h2 class="section-title">
            Specialists who know<br />
            the metal and the road.
          </h2>
          <p class="workshop-details-copy">
            Our technicians work directly with buyers to walk through compression logs,
            suspension bushings, service history, and long-term maintenance schedules in plain terms.
          </p>

          <div class="service-tiers-list">
            <div
              v-for="service in servicePackages"
              :key="service.name"
              class="service-tier-row"
            >
              <div>
                <div class="service-tier-name">{{ service.name }}</div>
                <div class="service-tier-meta">{{ service.scope }} · {{ service.turnaround }}</div>
              </div>

              <button
                type="button"
                class="service-book-btn"
                @click="openBookingModal(service)"
              >
                <span>Schedule</span>
                <span>↗</span>
              </button>
            </div>
          </div>

          <div class="workshop-actions-row">
            <button
              type="button"
              class="btn-primary btn-hero"
              @click="$emit('navigate', { page: 'collection' })"
            >
              Explore certified collection ↗
            </button>
          </div>
        </div>
      </div>
    </section>

    <!-- Shared site footer -->
    <Footer @navigate="$emit('navigate', $event)" />

    <!-- Workshop Booking Modal -->
    <div
      v-if="selectedService"
      class="workshop-modal-backdrop"
      @click.self="selectedService = null"
    >
      <div class="workshop-modal">
        <button
          type="button"
          class="modal-close-btn"
          aria-label="Close modal"
          @click="selectedService = null"
        >
          ✕
        </button>

        <span class="section-eyebrow">WORKSHOP APPOINTMENT</span>
        <h3 class="workshop-modal-title">{{ selectedService.name }}</h3>
        <p class="workshop-modal-desc">
          {{ selectedService.scope }} — Estimated turnaround: {{ selectedService.turnaround }}.
        </p>

        <div v-if="!bookingSent" class="workshop-modal-actions">
          <button
            type="button"
            class="btn-primary btn-hero"
            @click="bookingSent = true"
          >
            Confirm bay request ↗
          </button>
        </div>
        <p v-else class="workshop-confirmed-text">
          ✓ Bay request logged. Our workshop coordinator will confirm your slot shortly.
        </p>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import Navbar from '../components/navbar.vue'
import Footer from '../components/footer.vue'
import '../css/base.css'
import '../css/hero.css'
import '../css/sections.css'
import '../css/pages/workshop.css'

defineProps({
  lang: {
    type: String,
    default: 'EN'
  }
})

defineEmits(['navigate', 'toggle-lang'])

// Encode image paths with spaces inside public/img
const assetPath = (path) => encodeURI(path)

// Modal and bay showcase state
const selectedService = ref(null)
const bookingSent = ref(false)
const featuredBayImage = assetPath('/img/catalog/catalog - 4.png')

// Technical inspection stations across workshop bays
const workshopStations = [
  {
    code: 'BAY / 01',
    bay: 'POWERTRAIN & DIAGNOSTICS',
    title: 'Engine, Compression & Driveline',
    description: 'Full mechanical health verification across classic air-cooled, inline, V8, and V12 powertrains.',
    checks: [
      'Cylinder compression & leak-down testing',
      'Fluid analysis, cooling & leak inspection',
      'Clutch, gearbox & differential engagement'
    ]
  },
  {
    code: 'BAY / 02',
    bay: 'CHASSIS & SUSPENSION',
    title: 'Geometry, Brakes & Road Feel',
    description: 'Calibration of dampers, steering rack precision, and braking consistency under load.',
    checks: [
      'Four-wheel alignment & ride-height check',
      'Brake rotor thickness & hydraulic pressure',
      'Control arm bushings & underbody inspection'
    ]
  },
  {
    code: 'BAY / 03',
    bay: 'PROVENANCE & DETAILING',
    title: 'Bodywork, Paint Depth & Cabin',
    description: 'Documentation of original panels, paint micrometer readings, and interior trim preservation.',
    checks: [
      'Digital paint-depth mapping across panels',
      'Service ledger & VIN provenance verification',
      'Leather conditioning & switchgear check'
    ]
  }
]

// Bookable workshop services
const servicePackages = [
  {
    name: 'Pre-Purchase Mechanical Audit',
    scope: 'Full compression, undercarriage, paint & road test report',
    turnaround: '90 min'
  },
  {
    name: 'Annual Workshop Service & Tuning',
    scope: 'Fluids, filters, ignition/ECU check & chassis inspection',
    turnaround: '1 day'
  },
  {
    name: 'Concours Detailing & Preservation',
    scope: 'Multi-stage paint correction, protection & cabin restoration',
    turnaround: '2–3 days'
  }
]

// Smoothly scroll to the inspection protocol section
const scrollToInspection = () => {
  const el = document.querySelector('#inspection-protocol')
  if (el) {
    el.scrollIntoView({ behavior: 'smooth' })
  }
}

// Open workshop appointment modal
const openBookingModal = (service) => {
  bookingSent.value = false
  selectedService.value = service
}

// Hide broken image element if file extension differs
const handleImageError = (event) => {
  event.target.style.display = 'none'
}
</script>